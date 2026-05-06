# DevOps Kubernetes (K3s) Project

This project demonstrates:

- K3s (Lightweight Kubernetes) setup
- Deployment with 2 replicas
- Nginx container running in pods
- Service exposure using NodePort

## Apply Deployment

kubectl apply -f k8s/deployment.yaml

## Apply Service

kubectl apply -f k8s/service.yaml

## Verify

kubectl get pods
kubectl get svc

## Access

http://localhost:30007
