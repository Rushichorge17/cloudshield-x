# CloudShield X — Kubernetes Deployment Runbook

## 1. Prerequisites

- Linux or WSL2
- Docker
- Minikube
- kubectl
- CloudShield X application images
- Git

## 2. Start Kubernetes

```bash
docker compose stop
minikube start -p devops --driver=docker
kubectl config use-context devops
kubectl get nodes
```

## 3. Load Application Images

```bash
minikube image load cloudshield-backend:v1 -p devops
minikube image load cloudshield-frontend:v2 -p devops
minikube image load mongo:7.0 -p devops
```

## 4. Create Namespace

```bash
kubectl apply -f k8s/namespace.yaml
```

## 5. Configure Application

```bash
kubectl apply -f k8s/configmaps/backend-config.yaml
kubectl get secret cloudshield-backend-secret -n cloudshield
```

If the Secret does not exist, create it:

```bash
kubectl create secret generic cloudshield-backend-secret \
--from-literal=JWT_SECRET="$(openssl rand -hex 32)" \
-n cloudshield
```

Never commit actual Secret values to GitHub.

## 6. Deploy MongoDB

```bash
kubectl apply -f k8s/mongodb/
kubectl rollout status statefulset/cloudshield-mongodb -n cloudshield
kubectl get pvc -n cloudshield
kubectl get pv
```

## 7. Deploy Backend

```bash
kubectl apply -f k8s/backend/
kubectl rollout status deployment/cloudshield-backend -n cloudshield
```

## 8. Deploy Frontend

```bash
kubectl apply -f k8s/frontend/
kubectl rollout status deployment/cloudshield-frontend -n cloudshield
```

## 9. Access Application

```bash
kubectl port-forward svc/cloudshield-frontend 8080:80 -n cloudshield
```

Website: http://localhost:8080

API: http://localhost:8080/api/products

A fresh database may require sample data initialization. Never run the destructive application seeder against an existing database containing important data.

## 10. Verify Application Health

```bash
kubectl get pods,svc,pvc -n cloudshield
kubectl get pv
curl -i http://localhost:8080/api/products
```

Verify the website, product listing, login and cart functionality.

## 11. Resource Monitoring

```bash
minikube addons enable metrics-server -p devops
kubectl top nodes
kubectl top pods -n cloudshield
```

## 12. Troubleshooting

```bash
kubectl describe pod POD_NAME -n cloudshield
kubectl logs POD_NAME -n cloudshield
kubectl logs POD_NAME -n cloudshield --previous
kubectl get events -n cloudshield --sort-by=.lastTimestamp
kubectl get endpointslice -n cloudshield
```

## 13. Failure Testing

Use the isolated manifests under k8s/tests to demonstrate liveness and readiness probe behaviour.

Apply individual test manifests only when performing controlled experiments. Delete temporary test resources after completion.

## 14. Stop Environment

```bash
minikube stop -p devops
```

Do not delete persistent volumes or the Minikube cluster when existing database data must be preserved.

## 15. Security and Operational Limitations

This is a local learning environment. Production deployment requires database authentication, stronger secret management, network policies, backups, vulnerability scanning, monitoring and high availability.# CloudShield X — Kubernetes Deployment Runbook

## 1. Prerequisites

- Linux or WSL2
- Docker
- Minikube
- kubectl
- CloudShield X application images
- Git

## 2. Start Kubernetes

```bash
docker compose stop
minikube start -p devops --driver=docker
kubectl config use-context devops
kubectl get nodes
```

## 3. Load Application Images

```bash
minikube image load cloudshield-backend:v1 -p devops
minikube image load cloudshield-frontend:v2 -p devops
minikube image load mongo:7.0 -p devops
```

## 4. Create Namespace

```bash
kubectl apply -f k8s/namespace.yaml
```

## 5. Configure Application

```bash
kubectl apply -f k8s/configmaps/backend-config.yaml
kubectl get secret cloudshield-backend-secret -n cloudshield
```

If the Secret does not exist, create it:

```bash
kubectl create secret generic cloudshield-backend-secret \
--from-literal=JWT_SECRET="$(openssl rand -hex 32)" \
-n cloudshield
```

Never commit actual Secret values to GitHub.

## 6. Deploy MongoDB

```bash
kubectl apply -f k8s/mongodb/
kubectl rollout status statefulset/cloudshield-mongodb -n cloudshield
kubectl get pvc -n cloudshield
kubectl get pv
```

## 7. Deploy Backend

```bash
kubectl apply -f k8s/backend/
kubectl rollout status deployment/cloudshield-backend -n cloudshield
```

## 8. Deploy Frontend

```bash
kubectl apply -f k8s/frontend/
kubectl rollout status deployment/cloudshield-frontend -n cloudshield
```

## 9. Access Application

```bash
kubectl port-forward svc/cloudshield-frontend 8080:80 -n cloudshield
```

Website: http://localhost:8080

API: http://localhost:8080/api/products

A fresh database may require sample data initialization. Never run the destructive application seeder against an existing database containing important data.

## 10. Verify Application Health

```bash
kubectl get pods,svc,pvc -n cloudshield
kubectl get pv
curl -i http://localhost:8080/api/products
```

Verify the website, product listing, login and cart functionality.

## 11. Resource Monitoring

```bash
minikube addons enable metrics-server -p devops
kubectl top nodes
kubectl top pods -n cloudshield
```

## 12. Troubleshooting

```bash
kubectl describe pod POD_NAME -n cloudshield
kubectl logs POD_NAME -n cloudshield
kubectl logs POD_NAME -n cloudshield --previous
kubectl get events -n cloudshield --sort-by=.lastTimestamp
kubectl get endpointslice -n cloudshield
```

## 13. Failure Testing

Use the isolated manifests under k8s/tests to demonstrate liveness and readiness probe behaviour.

Apply individual test manifests only when performing controlled experiments. Delete temporary test resources after completion.

## 14. Stop Environment

```bash
minikube stop -p devops
```

Do not delete persistent volumes or the Minikube cluster when existing database data must be preserved.

## 15. Security and Operational Limitations

This is a local learning environment. Production deployment requires database authentication, stronger secret management, network policies, backups, vulnerability scanning, monitoring and high availability.