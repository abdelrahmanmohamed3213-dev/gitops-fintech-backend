# Fintech Backend GitOps

A Kubernetes and Argo CD GitOps configuration for deploying a three-replica
fintech backend demo into the `investing` namespace.

The repository uses Kubernetes manifests as the source of truth. Argo CD
continuously compares these files with the cluster state and reconciles any
configuration drift.

## Architecture

- **Namespace:** `investing`
- **Deployment:** `fintech-deployment`
- **Replicas:** 3
- **Container:** `kennethreitz/httpbin:latest`
- **Service:** `fintech-service` on port `80`
- **Configuration:** `TITLE_APP` is loaded from the `fintech-configmap`
  ConfigMap
- **Deployment strategy:** Rolling update with one extra pod and zero
  unavailable pods

## Repository Structure

```text
.
├── namespace.yaml
├── configmap.yaml
├── deployment.yaml
└── service.yaml
```

## Argo CD

Create an Argo CD `Application` that uses this repository and deploys the
manifests to the `investing` namespace:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: fintech-backend
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/abdelrahmanmohamed3213-dev/gitops-fintech-backend.git
    targetRevision: main
    path: .
  destination:
    server: https://kubernetes.default.svc
    namespace: investing
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Apply the Application after Argo CD is installed:

```bash
kubectl apply -f fintech-backend-app.yaml
```

## Manual Deployment

The manifests can also be applied directly with kubectl:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

To remove the deployed resources:

```bash
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
kubectl delete -f configmap.yaml
kubectl delete -f namespace.yaml
```

## Verification

Check the namespace and workload status:

```bash
kubectl get all -n investing
kubectl get pods -n investing
kubectl get deployment fintech-deployment -n investing
kubectl get configmap fintech-configmap -n investing
```

Verify the Service locally:

```bash
kubectl port-forward -n investing service/fintech-service 8080:80
```

Then open `http://localhost:8080` in a browser or run:

```bash
curl http://localhost:8080
```

## Deployment Screenshots

![Argo CD application details showing a healthy, synced deployment and its Kubernetes resources](image/fintech-app-ApplicationDetailsTree-ArgoCD.png)