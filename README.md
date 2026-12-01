# Local Kubernetes Lab

A hands-on local Kubernetes reference project running on a single-node Minikube cluster with the Docker driver. It covers containerizing a custom Nginx web dashboard (`workload-console:v1`), deploying a standalone Pod, managing two replicas with self-healing via a Deployment, exposing the workload externally with a `NodePort` Service, and inspecting cluster health, events, and container logs.

## Architecture & Workflow

```
Workstation (Ubuntu / Docker / kubectl)
  └── Minikube Cluster (Docker driver)
        └── default namespace
              ├── workload-console-pod (Pod -> port 7080)
              ├── workload-console-deployment (Deployment, 2 replicas -> port 7080)
              └── workload-console-service (Service, NodePort 80:30080/TCP -> targetPort 7080)
```

## Repository Structure
```
local-kubernetes-lab/
├── app/
│   ├── Dockerfile
│   ├── index.html
│   └── nginx.conf
├── k8s/
│   ├── pod.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── .gitignore
├── PROJECT_NOTES.md
└── README.md
```

## Prerequisites

OS: Ubuntu Linux

Container Runtime: Docker Engine

Cluster & CLI: Minikube and kubectl

Container Image: workload-console:v1 built inside Minikube's Docker daemon (eval $(minikube docker-env) or minikube image build) listening on port 7080

## Step-by-Step Usage
1. Start the Local Cluster
```
minikube start --driver=docker --memory=2048m --cpus=2
kubectl get nodes -o wide
```
2. Deploy the Standalone Pod
```
kubectl apply -f k8s/pod.yaml -n default
kubectl get pods -n default -o wide
```
3. Deploy Replicas & Verify Self-Healing
```
kubectl apply -f k8s/deployment.yaml -n default
kubectl get deployments,replicasets,pods -l app=workload-console -o wide
```
To verify automatic Pod recreation, delete one Deployment-managed Pod and check the replica list:
```
POD_TO_TEST=$(kubectl get pods -l app=workload-console -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD_TO_TEST" -n default
kubectl get pods -l app=workload-console
```
4. Expose the Workload via NodePort Service
```
kubectl apply -f k8s/service.yaml -n default
kubectl get svc,endpoints workload-console-service -n default
```
Retrieve the local service URL and check HTTP reachability:
```
minikube service workload-console-service --url
curl -I <printed-minikube-service-url>
```
5. Inspect Cluster State, Events, and Logs
```
kubectl get all -n default -o wide
kubectl describe svc workload-console-service -n default
kubectl get events -n default --sort-by=.lastTimestamp | tail -n 15
kubectl logs -l app=workload-console -n default --tail=20
```
Cleanup

Stop Minikube to pause resource usage while keeping cluster state, or delete it to free disk space:
```
minikube stop
# Or remove the cluster completely:
# minikube delete
