# Kubernetes & Docker Demo (`kubernetes-demo`)

A hands-on Node.js (Express) project built to learn and revise **Docker**, **Docker Compose**, **kubectl**, and **Minikube** end-to-end.

---

## Quick Revision Map

> Need a 60-second refresher? Here is how every piece in this repo fits together:

```text
Source Code (index.js)
   │
   ▼  docker build (Dockerfile + .dockerignore)
Container Image (rahilmaiyani/kubernetes-demo-api:latest)
   │
   ├──► Local Dev: docker compose up  ──► 1 container, live reload (node --watch)
   │
   └──► Kubernetes (Minikube): kubectl apply -f k8s/
           ├── Deployment (k8s/deployment.yaml) ──► manages ReplicaSet ──► 2 Pods
           │      ├── Env via Downward API (POD_NAME = metadata.name)
           │      ├── Requests / Limits (CPU & Memory)
           │      └── Probes (/readyz readiness, /healthz liveness)
           └── Service (k8s/service.yaml, NodePort) ──► load-balances port 3000 across Pods
```

---

## Project Structure

| File | Purpose |
| :--- | :--- |
| [index.js](index.js) | Express v5 API exposing `/`, `/readyz`, and `/healthz` on port `3000`. |
| [package.json](package.json) | ESM Node project (`"type": "module"`) with `start`, `dev` (`node --watch`), and `deploy` scripts. |
| [Dockerfile](Dockerfile) | Multi-layer Alpine container image running as non-root `USER node`. |
| [.dockerignore](.dockerignore) | Prevents `node_modules`, `.git`, and metadata files from bloating the Docker build context. |
| [docker-compose.yaml](docker-compose.yaml) | Local dev setup with bind mounts and hot reload (`npm run dev`). |
| [k8s/deployment.yaml](k8s/deployment.yaml) | Runs 2 replicas with resource bounds, Downward API `POD_NAME`, and health probes. |
| [k8s/service.yaml](k8s/service.yaml) | `NodePort` Service exposing pods on port `3000`. |
| [deploy.sh](deploy.sh) | Builds image, pushes to Docker Hub, and applies `k8s/` manifests. |
| `kubectl.exe` | Local Windows `kubectl` binary included in the repo root. |

---

## 1. Prerequisites & Tool Setup

Install these three tools on your machine:

1. **Docker** (Docker Desktop on Windows/macOS, or Docker Engine on Linux) — builds and runs containers, and acts as the default container driver for Minikube.
2. **`kubectl`** — the Kubernetes CLI used to talk to the cluster API server.
   - *Note:* On Windows, `kubectl.exe` is already in this repository root (you can run `.\kubectl.exe` or add it/your own install to `PATH`).
3. **Minikube** — runs a single-node Kubernetes cluster locally inside a container or VM.

### Installation Quick Links / Commands

- **Windows (winget / Chocolatey):**
  ```powershell
  winget install Docker.DockerDesktop
  winget install Kubernetes.kubectl
  winget install Kubernetes.minikube
  ```
- **macOS (Homebrew):**
  ```bash
  brew install --cask docker
  brew install kubectl minikube
  ```
- **Verify installations:**
  ```bash
  docker --version
  kubectl version --client
  minikube version
  ```

---

## 2. Docker Concepts & Commands

### Key Concepts Used in This Project

| Concept | What It Means | Where You See It Here |
| :--- | :--- | :--- |
| **Image vs Container** | An **image** is an immutable blueprint/snapshot; a **container** is a running instance of that image. | Built from `Dockerfile`, run as `node-api`. |
| **Base Image (`FROM`)** | Minimal OS + runtime starting point. `alpine` keeps image size small. | `FROM node:26-alpine AS base` in [Dockerfile](Dockerfile). |
| **Layer Caching** | Docker caches each instruction. Copying `package*.json` and running `npm ci` *before* `COPY . .` means changing `index.js` does **not** reinstall `node_modules`. | Lines 4–8 in [Dockerfile](Dockerfile). |
| **`.dockerignore`** | Excludes local `node_modules`, `.git`, etc., from the build context so builds stay fast and clean. | [.dockerignore](.dockerignore). |
| **Least Privilege (`USER`)** | Running as non-root `node` instead of `root` limits blast radius if the app is compromised. | `USER node` in [Dockerfile](Dockerfile). |
| **`npm ci --omit=dev`** | Clean install strictly from `package-lock.json` without `devDependencies`, ideal for production images. | Line 6 in [Dockerfile](Dockerfile). |
| **Docker Compose & Volumes** | Defines multi-container/dev workflows. Mounting `.:/app` syncs code changes live, while `/app/node_modules` (anonymous volume) prevents the host folder from overwriting the container's `node_modules`. | [docker-compose.yaml](docker-compose.yaml). |

### Run Locally with Docker

**Option A — Plain Docker (Production-like):**
```bash
# 1. Build the image
docker build -t kubernetes-demo-api:local .

# 2. Run a container mapping host:3000 -> container:3000
docker run -d -p 3000:3000 --name demo-api kubernetes-demo-api:local

# 3. Test endpoints
curl http://localhost:3000/
curl http://localhost:3000/readyz
curl http://localhost:3000/healthz

# 4. Inspect & clean up
docker logs -f demo-api
docker rm -f demo-api
```

**Option B — Docker Compose (Development with Hot Reload):**
```bash
# Starts container with `npm run dev` (node --watch index.js) and volume mounts
docker compose up --build

# Stop and remove containers/network
docker compose down
```

### Essential Docker Cheatsheet

```bash
docker images                  # List local images
docker ps -a                   # List running & stopped containers
docker logs <container>        # View stdout/stderr logs
docker exec -it <container> sh # Open a shell inside a running container
docker build -t <user>/<repo>:<tag> .
docker push <user>/<repo>:<tag>
```

---

## 3. Kubernetes Concepts (via `k8s/` Manifests)

### Cluster Architecture at a Glance

- **Control Plane** (brain of the cluster):
  - **`kube-apiserver`**: Front door for all `kubectl` commands and REST requests.
  - **`etcd`**: Key-value store holding all cluster state.
  - **`kube-scheduler`**: Decides which Node a new Pod runs on.
  - **`kube-controller-manager`**: Watches desired vs actual state (e.g., keeps `replicas: 2` alive).
- **Worker Node** (where your app runs; Minikube combines Control Plane + Worker in one node):
  - **`kubelet`**: Agent on each node that ensures containers in Pods are running.
  - **`kube-proxy`**: Maintains network rules so Services can route traffic to Pods.
  - **Container Runtime** (e.g., containerd/Docker): Pulls images and runs containers.

### Concepts Demonstrated in This Repo

1. **Pod**
   - The smallest deployable unit in Kubernetes (wraps one or more containers sharing network/IP and storage).
   - Pods are **ephemeral**—if one crashes, Kubernetes replaces it with a new Pod and a new IP.

2. **Deployment & ReplicaSet ([k8s/deployment.yaml](k8s/deployment.yaml))**
   - You don't create bare Pods in production; you declare a `Deployment`.
   - `Deployment` manages a `ReplicaSet`, which ensures `replicas: 2` matching `selector.matchLabels` (`app: kubernetes-demo-api`) are always running.
   - Enables **zero-downtime rolling updates** and **rollbacks**.

3. **Downward API (`fieldRef`)**
   - Injects Pod metadata directly as environment variables without calling the K8s API from code:
     ```yaml
     - name: POD_NAME
       valueFrom:
         fieldRef:
           fieldPath: metadata.name
     ```
   - Visiting `GET /` returns `"pod": "<pod-name>"` so you can visually verify load balancing between the 2 replicas!

4. **Resource Requests & Limits**
   - `requests` (`100m` CPU, `128Mi` RAM): Minimum guaranteed resources used by the **scheduler** to place the Pod.
   - `limits` (`500m` CPU, `512Mi` RAM): Hard ceiling (`CPU` gets throttled; exceeding `memory` triggers an `OOMKilled` restart).

5. **Health Probes (`readinessProbe` vs `livenessProbe`)**
   - **`readinessProbe` (`/readyz`)**: *"Can this Pod receive traffic right now?"* If it fails, the Pod is removed from Service endpoints (no traffic sent to it), **not** restarted.
   - **`livenessProbe` (`/healthz`)**: *"Is this container alive or deadlocked?"* If it fails repeatedly, `kubelet` **restarts** the container.

6. **Service ([k8s/service.yaml](k8s/service.yaml))**
   - Because Pod IPs change whenever Pods restart, a `Service` provides a **stable virtual IP and DNS name** and load-balances across all ready Pods matching `selector: { app: kubernetes-demo-api }`.
   - `port: 3000` is the Service port; `targetPort: 3000` is the container's `containerPort`.
   - **Common Service Types:**
     - `ClusterIP` (default): Reachable only inside the cluster.
     - `NodePort`: Exposes the Service on `<NodeIP>:<30000-32767>` for external access (used in this repo).
     - `LoadBalancer`: Provisions a cloud provider's external load balancer (or `minikube tunnel` locally).

---

## 4. Minikube & `kubectl` Hands-On Workflow

### Step 1: Start Minikube

Make sure Docker Desktop/Engine is running first, then start your local cluster:

```bash
minikube start
minikube status
```

*(Optional)* Open the visual Kubernetes dashboard in a new terminal:
```bash
minikube dashboard
```

### Step 2: Deploy the App

> **Important Note on Images:** [k8s/deployment.yaml](k8s/deployment.yaml) points to `rahilmaiyani/kubernetes-demo-api:latest`.
> - If you want to deploy **without** editing anything, Kubernetes will pull that public image from Docker Hub.
> - If you edit `index.js` and want Minikube to run **your own local build** without pushing to Docker Hub, load it into Minikube directly (or update `USERNAME` in [deploy.sh](deploy.sh) and `image:` in [k8s/deployment.yaml](k8s/deployment.yaml)).

**Path A — Apply existing manifests (or use `deploy.sh`):**
```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```
*(Or run `npm run deploy` / `sh deploy.sh` if you are logged into Docker Hub under your own `USERNAME`.)*

**Path B — Build & test local code changes in Minikube (no Docker Hub push needed):**
```powershell
# PowerShell: point Docker CLI at Minikube's internal Docker daemon
& minikube -p minikube docker-env --shell powershell | Invoke-Expression

# Build using the exact image tag referenced in k8s/deployment.yaml
docker build -t rahilmaiyani/kubernetes-demo-api:latest .
```
*(On Bash/macOS/Linux, use `eval $(minikube docker-env)` instead of the PowerShell line. Also set `imagePullPolicy: IfNotPresent` or `Never` in `k8s/deployment.yaml` so Kubernetes uses your local image instead of pulling `:latest` from Docker Hub.)*

### Step 3: Verify Pods & Services

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

Wait until both Pods show `STATUS: Running` and `READY: 1/1`.

### Step 4: Access the Service & Observe Load Balancing

Because `k8s/service.yaml` uses `type: NodePort`, expose it with Minikube:

```bash
minikube service kubernetes-demo-api-service --url
```

Copy the printed URL (or use port-forwarding as an alternative):
```bash
kubectl port-forward service/kubernetes-demo-api-service 3000:3000
```

Hit `http://localhost:3000/` multiple times—notice the `pod` field in the JSON response alternates between your two replica Pod names:
```json
{
  "message": "Hello, World! from container",
  "service": "hello-node",
  "pod": "kubernetes-demo-api-xxxxxxxxxx-yyyyy",
  "time": "2026-..."
}
```

### Step 5: Practice Scaling, Rolling Updates & Rollbacks

```bash
# Scale up to 4 replicas, then back to 2
kubectl scale deployment/kubernetes-demo-api --replicas=4
kubectl get pods -w
kubectl scale deployment/kubernetes-demo-api --replicas=2

# Trigger a restart / rollout and inspect history
kubectl rollout restart deployment/kubernetes-demo-api
kubectl rollout status deployment/kubernetes-demo-api
kubectl rollout history deployment/kubernetes-demo-api

# Roll back to previous revision if something breaks
kubectl rollout undo deployment/kubernetes-demo-api
```

### Step 6: Clean Up

```bash
# Delete the app's Kubernetes resources
kubectl delete -f k8s/

# Pause or destroy the Minikube cluster
minikube stop      # pauses cluster (keeps state)
minikube delete    # removes cluster completely
```

---

## 5. `kubectl` Quick Revision Cheatsheet

| Task | Command |
| :--- | :--- |
| **Apply manifests** | `kubectl apply -f k8s/` |
| **Delete manifests** | `kubectl delete -f k8s/` |
| **List resources** | `kubectl get all` (or `pods`, `svc`, `deploy`, `rs`, `nodes`) |
| **Watch live changes** | `kubectl get pods -w` |
| **Debug a failing Pod** | `kubectl describe pod <pod-name>` (check **Events** at the bottom) |
| **View container logs** | `kubectl logs <pod-name>` (`-f` to stream, `--previous` if crashed) |
| **Exec into a Pod** | `kubectl exec -it <pod-name> -- sh` |
| **Check resource usage** | `kubectl top pods` *(requires `minikube addons enable metrics-server`)* |
| **Check cluster context** | `kubectl config current-context` |
| **Explain any YAML field** | `kubectl explain deployment.spec.template.spec.containers.readinessProbe` |

---

## 6. Quick Conceptual Self-Check

- **Why have both `/readyz` and `/healthz`?**
  `/readyz` pauses incoming traffic while an app boots or loses a dependency; `/healthz` restarts a stuck process.
- **Why does `Dockerfile` copy `package*.json` before `COPY . .`?**
  To preserve Docker's layer cache so code edits don't trigger a fresh `npm ci`.
- **Why does `docker-compose.yaml` mount both `.:/app` and `/app/node_modules`?**
  The bind mount syncs source code from host to container, while the anonymous `/app/node_modules` volume keeps the container's Linux-built dependencies from being hidden by the host directory.
- **Why do we need a `Service` if a `Deployment` already runs Pods?**
  Pods get new random IPs every time they are recreated or scaled; a `Service` gives a stable endpoint and load-balances across healthy (`Ready`) Pods using label selectors.
- **What happens if a Pod exceeds its CPU limit vs Memory limit?**
  CPU is throttled; Memory triggers an `OOMKilled` termination and container restart.
