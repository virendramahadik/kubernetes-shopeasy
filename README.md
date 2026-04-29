# ShopEasy Kubernetes Deployment

A production-ready Kubernetes setup for ShopEasy app.

## Files
| File | Purpose |
|------|---------|
| namespace.yaml | Isolates ShopEasy resources |
| configmap.yaml | Non-sensitive config (DB_URL, DB_PORT) |
| secret.yaml | Sensitive config (DB_PASSWORD) |
| pvc.yaml | Persistent storage for uploads |
| deployment.yaml | Runs 3 app replicas with self-healing |
| service.yaml | Internal load balancer (ClusterIP) |

## Apply all at once
```bash
kubectl apply -f .
```

## Cleanup
```bash
kubectl delete namespace shopeasy
```
