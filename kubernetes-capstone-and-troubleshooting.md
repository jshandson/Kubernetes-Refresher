# Kubernetes Capstone Manifest, Troubleshooting & Local Setup Guide

Welcome to the companion guide for the **Kubernetes Beginner Refresher Tutorial**. This document covers **Module 5 (The Capstone Production Stack)**, an in-depth **`kubectl` Troubleshooting & Debugging Field Guide**, and a step-by-step **Local Cluster Setup Guide** using Minikube and Kind.

---

## 1. Module 5: Capstone Multi-Object Production Stack

In production environments, applications are composed of multiple interconnected Kubernetes objects. Rather than applying disconnected YAML files, administrators group related resources into unified manifest stacks.

### 1.1 Complete Multi-Object Manifest (`capstone-stack.yaml`)

```yaml
# ==============================================================================
# 1. CONFIGURATION DATA (Non-Sensitive Settings)
# ==============================================================================
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: default
  labels:
    app: production-web
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
---
# ==============================================================================
# 2. SENSITIVE CREDENTIALS (Base64 Encoded Secrets)
# ==============================================================================
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
  namespace: default
  labels:
    app: production-web
type: Opaque
data:
  # Values are base64 encoded ("supersecretpassword" and "adminuser")
  DB_PASSWORD: c3VwZXJzZWNyZXRwYXNzd29yZA==
  DB_USER: YWRtaW51c2Vy
---
# ==============================================================================
# 3. PERSISTENT STORAGE CLAIM (Database Storage Request)
# ==============================================================================
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-storage-pvc
  namespace: default
  labels:
    app: production-web
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 10Gi
---
# ==============================================================================
# 4. WORKLOAD DEPLOYMENT (Application Pods & ReplicaSet)
# ==============================================================================
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app-deployment
  namespace: default
  labels:
    app: production-web
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
  selector:
    matchLabels:
      app: production-web
  template:
    metadata:
      labels:
        app: production-web
    spec:
      volumes:
        - name: db-data-volume
          persistentVolumeClaim:
            claimName: db-storage-pvc
        - name: secret-volume
          secret:
            secretName: app-secret
      containers:
        - name: web-container
          image: nginx:1.25-alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: "64Mi"
              cpu: "250m"
            limits:
              memory: "128Mi"
              cpu: "500m"
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secret
                  key: DB_PASSWORD
          volumeMounts:
            - name: db-data-volume
              mountPath: /var/lib/app/data
            - name: secret-volume
              mountPath: /etc/secrets
              readOnly: true
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 15
            periodSeconds: 20
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
---
# ==============================================================================
# 5. SERVICE DISCOVERY (Internal ClusterIP VIP)
# ==============================================================================
apiVersion: v1
kind: Service
metadata:
  name: web-app-service
  namespace: default
  labels:
    app: production-web
spec:
  type: ClusterIP
  selector:
    app: production-web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
---
# ==============================================================================
# 6. LAYER 7 INGRESS ROUTER (External HTTP Routing)
# ==============================================================================
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-app-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-app-service
                port:
                  number: 80
```

---

### 1.2 Deployment & Verification Sequence

To apply and verify this full production stack on a cluster:

```bash
# 1. Apply the complete multi-object stack
kubectl apply -f capstone-stack.yaml

# 2. Check rollout status of the Deployment
kubectl rollout status deployment/web-app-deployment

# 3. Verify all created resources
kubectl get configmap,secret,pvc,deployment,service,ingress -l app=production-web

# 4. Test internal connectivity via port forwarding
kubectl port-forward svc/web-app-service 8080:80
# Visit http://localhost:8080 in your browser
```

---

## 2. Hands-On `kubectl` Debugging & Troubleshooting Field Guide

When workloads fail in Kubernetes, diagnosing the issue systematically prevents wasted time. 

### 2.1 The 4-Step Triage Workflow

```
[ Step 1: Check High-Level Status ] ──> kubectl get pods -A
                 │
                 ▼
[ Step 2: Inspect Events & Reasons ] ──> kubectl describe pod <pod-name>
                 │
                 ▼
[ Step 3: Read Application Logs ] ───> kubectl logs <pod-name> [--previous]
                 │
                 ▼
[ Step 4: Shell Into Container ] ────> kubectl exec -it <pod-name> -- /bin/sh
```

---

### 2.2 Troubleshooting Failure Scenarios

#### Scenario A: `CrashLoopBackOff`
* **Symptom**: The Pod boots, crashes, restarts, and enters a repeating crash loop.
* **Root Causes**:
  1. Application code threw an uncaught exception on startup.
  2. Missing environment variable or file dependency.
  3. Misconfigured liveness probe checking the wrong port or path.
* **Diagnostic Commands**:
  ```bash
  # Check current logs
  kubectl logs <pod-name>
  
  # Check logs of the PREVIOUS failed container instance
  kubectl logs <pod-name> --previous
  
  # Inspect liveness probe configuration and exit code
  kubectl describe pod <pod-name>
  ```
* **Resolution**: Fix application startup code, update `ConfigMap`/`Secret` keys, or adjust probe `initialDelaySeconds`.

---

#### Scenario B: `ImagePullBackOff` / `ErrImagePull`
* **Symptom**: The Pod remains stuck in `ImagePullBackOff` status.
* **Root Causes**:
  1. Image tag or repository name is misspelled (e.g., `ngnix:latest` instead of `nginx:latest`).
  2. The image registry requires authentication and `imagePullSecrets` is missing.
  3. Container registry rate limits exceeded (Docker Hub 429).
* **Diagnostic Commands**:
  ```bash
  kubectl describe pod <pod-name>
  # Look under the "Events:" section at the bottom for image pull errors
  ```
* **Resolution**: Correct the image tag name in the manifest or create a registry credential secret:
  ```bash
  kubectl create secret docker-registry regcred \
    --docker-server=https://index.docker.io/v1/ \
    --docker-username=<your-username> \
    --docker-password=<your-password>
  ```

---

#### Scenario C: `Pending` Pod State
* **Symptom**: The Pod stays in `Pending` state indefinitely and is never assigned to a worker node.
* **Root Causes**:
  1. **Insufficient Resources**: No node has enough unallocated CPU or Memory to satisfy the Pod's `resources.requests`.
  2. **Unbound PVC**: The Pod requests a PVC that is not bound to any `PersistentVolume`.
  3. **Node Taints / Selectors**: Node selectors or taints prevent scheduling.
* **Diagnostic Commands**:
  ```bash
  # Read scheduler warnings in events
  kubectl describe pod <pod-name>
  
  # Check node capacity and resource allocations
  kubectl describe nodes
  
  # Check storage claim binding status
  kubectl get pvc
  ```
* **Resolution**: Scale up worker node capacity, lower container resource `requests`, or ensure storage provisioners match the declared `StorageClass`.

---

#### Scenario D: `CreateContainerConfigError` / `CreateContainerError`
* **Symptom**: Pod fails before container execution begins.
* **Root Causes**: A referenced `ConfigMap` or `Secret` name does not exist, or a specific `key` specified in `configMapKeyRef` is missing.
* **Diagnostic Commands**:
  ```bash
  kubectl describe pod <pod-name>
  ```
* **Resolution**: Verify Secret/ConfigMap names and data keys match the manifest exact case.

---

### 2.3 Essential Diagnostic Commands Cheat Sheet

| Task | Command |
| :--- | :--- |
| **Inspect Pod Events** | `kubectl describe pod <pod-name>` |
| **Tail Container Logs** | `kubectl logs -f <pod-name> -c <container-name>` |
| **Logs of Crashed Pod** | `kubectl logs <pod-name> --previous` |
| **Execute Shell in Pod** | `kubectl exec -it <pod-name> -- /bin/sh` |
| **Check Resource Usage** | `kubectl top nodes` / `kubectl top pods` |
| **Port Forward to Local** | `kubectl port-forward pod/<pod-name> 8080:80` |
| **View Real-Time Events** | `kubectl get events --sort-by='.metadata.creationTimestamp'` |

---

## 3. Local Cluster Setup Guide (Minikube & Kind)

To test your Kubernetes manifests on a developer laptop, you can set up a local cluster using **Minikube** or **Kind**.

### 3.1 Option A: Minikube Setup

Minikube runs a single-node or multi-node Kubernetes cluster inside a VM or Docker container on Linux, macOS, or Windows.

```bash
# 1. Start Minikube cluster with Docker driver
minikube start --driver=driver --cpus=4 --memory=8192

# 2. Enable built-in NGINX Ingress Controller addon
minikube addons enable ingress

# 3. Enable Metrics Server for resource tracking
minikube addons enable metrics-server

# 4. Access Minikube cluster CLI context
kubectl get nodes

# 5. Open local load balancer tunnel (keep running in separate terminal)
minikube tunnel
```

---

### 3.2 Option B: Kind (Kubernetes in Docker) Setup

Kind runs Kubernetes clusters using Docker container nodes. It is lightweight, fast, and ideal for local multi-node testing and CI/CD pipelines.

#### 1. Create Custom Multi-Node Config (`kind-config.yaml`)

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
  - role: worker
```

#### 2. Spin Up Cluster & Install Ingress Controller

```bash
# 1. Create multi-node cluster with port mappings
kind create cluster --config=kind-config.yaml --name=dev-cluster

# 2. Install NGINX Ingress Controller for Kind
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# 3. Wait for Ingress Controller to become ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s

# 4. Verify node status (1 control-plane, 2 workers)
kubectl get nodes
```
