# Kubernetes WebApp Deployment

This repository contains Kubernetes manifests for deploying a simple stateless web application with scaling enabled.

---

## 📌 Components
- **Deployment**: 3 replicas of Nginx (or Node.js app)
- **ConfigMap**: Provides environment variable `APP_ENV=prod`
- **Service**: ClusterIP exposing port 80 internally
- **Horizontal Pod Autoscaler (HPA)**: Scales pods between 3–10 when CPU > 70%

---

## ⚙️ Prerequisites
- Kubernetes cluster (Minikube, kind, EKS, GKE, AKS, etc.)
- `kubectl` CLI configured to talk to your cluster
- (Optional) Metrics server installed (required for HPA):
  ```bash
  kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
````

---

## 🚀 Steps to Deploy

```bash
# 1. Apply manifests
kubectl apply -f deployment.yaml

# 2. Verify resources
kubectl get all

# 3. Check ConfigMap
kubectl describe configmap webapp-config

# 4. Verify Deployment & Pods
kubectl get deployments
kubectl get pods -l app=webapp

# 5. Verify Service
kubectl get svc webapp-service

# 6. Verify HPA
kubectl get hpa webapp-hpa
```

---

## 🔍 Testing the Application

If using **Minikube**:

```bash
minikube service webapp-service --url
```

Open the provided URL in a browser or run:

```bash
curl $(minikube service webapp-service --url)
```

If using a **cloud cluster** (EKS/GKE/AKS), expose via LoadBalancer or Ingress for external access.

---

## 📈 Testing Autoscaling

Run a CPU load generator inside one pod:

```bash
kubectl exec -it <pod-name> -- /bin/sh
yes > /dev/null &
```

Check if HPA scales up pods:

```bash
kubectl get hpa -w
```

---

## 🧹 Cleanup

To remove resources:

```bash
kubectl delete -f deployment.yaml
```
* Stateless deployment with replicas
* ConfigMap usage for environment variables
* Service for internal communication
* HPA for auto-scaling based on CPU
