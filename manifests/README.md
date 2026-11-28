# Manifest for k8s resources

Create namespace:

```bash
kubectl apply -f manifest/namespace.yaml
```

Create deployment:

```bash
kubectl apply -f manifest/deployment.yaml
```

Create service:

```bash
kubectl apply -f manifest/service.yaml
```

The NodePort service expose port 30001 for receiving request to API endpoints