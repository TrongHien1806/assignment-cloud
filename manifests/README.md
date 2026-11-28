# Manifest for k8s resources

Create namespace, configmap, deployment, and service:

```bash
kubectl apply -f manifest/namespace.yaml
kubectl apply -f manifest/configmap.yaml
kubectl apply -f manifest/deployment.yaml
kubectl apply -f manifest/service.yaml
```

The NodePort service expose port 30001 for receiving request to API endpoints