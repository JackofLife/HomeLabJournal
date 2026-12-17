# Building a Local GitOps Pipeline: K3d, Argo CD, and Gitea (Air-Gapped)

## 📌 Objective
To build a fully local, persistent **GitOps Continuous Deployment (CD)** pipeline capable of automating Kubernetes state reconciliation without relying on external cloud resources or internet connectivity (simulating an air-gapped enterprise environment). This will eventually be used for self-hosted resources. 
---

## 🏗️ Phase 1: Environment Foundation

1. **WSL2 & Ubuntu Native Integration:**
   WSL2 alone acts as the virtualization engine, not a full Linux userland. I installed a native Ubuntu distribution (`wsl --install -d Ubuntu`) and restarted Docker Desktop so `kubectl`, `helm`, and Docker interactions ran natively without translation layers.

2. **Local Git Server (Gitea):**
   To simulate an enterprise VCS, I deployed a local Gitea instance via Docker.
   * *Architecture Note:* Instead of spinning up a resource-heavy PostgreSQL container, I utilized Gitea's native SQLite backend and mapped a persistent Docker volume (`gitea_data`) to ensure repository survival across host reboots.
   ```bash
   docker run -d --name=gitea -p 3000:3000 -p 222:22 -v gitea_data:/data gitea/gitea:latest
## ☸️ Phase 2: Cluster Provisioning
I used K3d (k3d-tools:5.8.3 / k3s:v1.31.5-k3s1) to spin up a lightweight, containerized Kubernetes cluster:

```bash
k3d cluster create platform-lab
```
Troubleshooting: Stale Kubeconfig Context
The Issue: After restarting Docker or switching host networks, kubectl get nodes failed with a connection timeout pointing to a stale API port (dial tcp <LOCAL_HOST_IP>:<STALE_PORT>: connectex).

The Fix: Verified active contexts and explicitly reset the context to re-establish the API connection:

```PowerShell
kubectl config get-contexts
kubectl config use-context docker-desktop
```
<img width="2368" height="1753" alt="Air-Gap_Verification_Terminal" src="https://github.com/user-attachments/assets/f26baf1e-dfbd-484d-a0aa-0c18b6315520" />


## 🚀 Phase 3: Argo CD Deployment & The Air-Gap Challenge
1. Bypassing the CRD Annotation Limit
Running a standard kubectl apply failed on applicationsets.argoproj.io with metadata.annotations: Too long: must have at most 262144 bytes, followed by field manager conflicts with kubectl-client-side-apply.

The Fix: Applied the upstream manifests using Server-Side Apply with --force-conflicts:

```bash
kubectl create namespace argocd
kubectl apply --server-side --force-conflicts -n argocd -f argocd-install.yaml
```

2. Retrieving the Initial Admin Secret
Decoded the auto-generated initial admin password via PowerShell:

```powershell
$secret = kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}"
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($secret))
```

3. Challenge: WSL2 Digest Stripping & ImagePullBackOff
The Issue: When simulating an air-gapped environment by stopping the cluster and disconnecting Wi-Fi, the K3s containerd runtime dropped its ephemeral image cache. Standard k3d image import commands failed due to a known WSL2/Docker Desktop bug that strips layer SHA256 digest metadata during tarball export, causing ErrImagePull and ImagePullBackOff on core Argo CD pods (Redis, Dex, Server).

The Solution: The Containerd "Hard-Load" Script
To bypass the K3d wrapper, I wrote a Bash script to parse running pods for required images, pull them locally, save them to physical tarballs, inject them directly into the K3d server node, and force raw ctr (containerd) to import them:

```bash
images=$(kubectl get pods -n argocd -o jsonpath="{.items[*].spec.containers[*].image} {.items[*].spec.initContainers[*].image}" | tr -s '[[:space:]]' '\n' | sort | uniq)

for image in $images; do
  echo "Hard-loading $image..."
  docker pull $image
  docker save $image -o temp_image.tar
  docker cp temp_image.tar k3d-platform-lab-server-0:/temp_image.tar
  docker exec k3d-platform-lab-server-0 ctr image import /temp_image.tar
  rm temp_image.tar
  docker exec k3d-platform-lab-server-0 rm /temp_image.tar
done
```

Verification: Deleted broken pods (kubectl delete pods --all -n argocd), disconnected Wi-Fi, stopped and restarted both platform-lab and gitea, and confirmed all Argo CD pods returned to Running completely offline.

## 🌐 Phase 4: Application Deployment (Nginx GitOps)
To test the pipeline without building a custom image, I created a declarative Nginx deployment under k8s/:

Persistent Volume Claim (k8s/pvc.yaml): Claimed 1Gi (nginx-logs-pvc, ReadWriteOnce) mounted to /var/log/nginx so access logs survive pod restarts.

ConfigMap (k8s/configmap.yaml): Injected a custom index.html (nginx-website-code) into /usr/share/nginx/html.

Deployment & Service (k8s/deployment.yaml): Tied the Nginx container, PVC, and ConfigMap together and exposed it via a NodePort service (nginx-gitops-service) on port 30080.
<img width="2516" height="1264" alt="Screenshot 2026-03-31 194051" src="https://github.com/user-attachments/assets/b0043d60-2324-47e7-a03c-b70b3900a110" />

Troubleshooting: Gitea URL Credential Encoding
The Issue: Pushing commits to the local Gitea remote failed authentication because the password contained an @ character, which Git parsed as the host delimiter.

The Fix: URL-encoded the @ character as %40 in the remote URL:

```Bash
git remote set-url origin http://<GIT_USER>:<URL_ENCODED_PASSWORD>@localhost:3000/<GIT_USER>/nginx-gitops-demo.git
```
<img width="2634" height="1536" alt="Docker_Desktop_Deployment_ _Git_Push" src="https://github.com/user-attachments/assets/1f5083b4-45d6-4063-818a-7954ddb55efc" />

## 🛠️ Phase 5: Operations & Local Access Recovery
When resuming the lab after a host reboot:

Verify Storage Handshake: Confirm the host-backed Persistent Volume (/run/desktop/mnt/host/<DRIVE_LETTER>/<STORAGE_DIR>) and PVC are bound (STATUS: Bound). If Pending, verify both manifests specify storageClassName: manual:

```PowerShell
kubectl get pv,pvc
```

Open Port-Forward Bridges: Run in two separate terminals to expose the internal cluster services to the host browser:

```PowerShell
# Window 1: Argo CD UI (https://localhost:8081)
kubectl port-forward svc/argocd-server -n argocd 8081:443 --address 0.0.0.0

# Window 2: Nginx Web App ([http://127.0.0.1:8082](http://127.0.0.1:8082))
kubectl port-forward svc/nginx-gitops-service 8082:80 --address 0.0.0.0
```

## Quick Recovery Checklist:

Connection Refused: Port-forwards snap when pods restart; terminate (Ctrl+C) and re-run the command.

Stale Webpage Version: Force a browser hard refresh (Ctrl+F5) to clear local cache.

Empty Namespace / OutOfSync: In the Argo CD UI, click Refresh, then Sync (check Replace if manifests need to be forced back into the cluster).

<img width="2866" height="1408" alt="Argo_CD_Application_Details_Tree" src="https://github.com/user-attachments/assets/6cd52458-a5e1-4377-abd1-b0e3147c733c" />


## 🔮 Future Scope
This lab covers the **Continuous Deployment (CD)** layer via Argo CD. A future iteration would introduce a **Continuous Integration (CI)** runner (e.g., Gitea Actions) to automate manifest linting, container image builds, and security scanning before Argo CD syncs changes.

  Drafted with assistance from Gemini, proofread and published by a human (me)
