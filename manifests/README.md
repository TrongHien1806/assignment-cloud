# Manifest for k8s resources

Create namespace, configmap, deployment, and service:

```bash
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml
```

The NodePort service expose port 30001 for receiving request to API endpoints