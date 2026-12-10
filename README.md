# Kubernetes E-Commerce Application Deployment

## Project Overview

This project demonstrates the deployment of a Flask-based E-Commerce application on a Kubernetes cluster using Minikube.

The application is containerized using Docker and deployed through Kubernetes Deployments, Services, and Ingress. Kubernetes features such as ConfigMaps, Secrets, health probes, resource management, scaling, and rolling updates are used to manage the application.

## Technologies Used

- Linux (Ubuntu on WSL 2)
- Docker
- Kubernetes
- Minikube
- kubectl
- YAML
- Flask
- NGINX Ingress Controller

## Architecture

GitHub Repository → Docker Image → Kubernetes Deployment → Kubernetes Service → Ingress → E-Commerce Application

## Project Implementation

### 1. Containerization
- Used Docker to package the Flask application.
- Used the application image `devops-ecommerce:2.2`.
- Loaded the image into the Minikube cluster.

### 2. Kubernetes Deployment
- Created a Deployment with two application replicas.
- Configured container ports and image pull policies.
- Used Kubernetes to maintain the desired number of replicas.

### 3. Service
- Created a ClusterIP Service.
- Enabled internal communication with application Pods.
- Connected Service traffic to the application container port.

### 4. Configuration Management
- Created ConfigMaps for application configuration.
- Created Secrets for sensitive configuration values.
- Injected configuration into containers using environment variables.

### 5. Resource Management
- Configured CPU and memory requests and limits.
- Added liveness and readiness probes using the application's `/health` endpoint.

### 6. Scaling and Self-Healing
- Practised manual Pod scaling.
- Tested Pod replacement after deletion.
- Explored Horizontal Pod Autoscaling.

### 7. Rolling Updates and Rollbacks
- Practised Deployment image updates.
- Simulated a failed image deployment.
- Used `kubectl rollout undo` to restore the previous working revision.

### 8. Ingress
- Enabled the NGINX Ingress Controller.
- Created an Ingress resource.
- Configured hostname-based routing using `ecommerce.local`.

### 9. Additional Kubernetes Concepts
- Persistent Volumes and Persistent Volume Claims
- Namespaces
- Role-Based Access Control (RBAC)
- DaemonSets
- StatefulSets
- Jobs and CronJobs

## Project Setup

### Prerequisites

- Ubuntu on WSL 2
- Docker
- kubectl
- Minikube

### Start Minikube

```bash
minikube start --driver=docker
```

### Load the Docker image

```bash
minikube image load devops-ecommerce:2.2
```

### Deploy Kubernetes manifests

```bash
kubectl apply -f k8s/
```

### Verify resources

```bash
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get ingress
```

### Access the application

For direct Service access:

```bash
kubectl port-forward service/ecommerce-service 8082:80
```

Open:

`http://localhost:8082`

For Ingress access, configure hostname resolution for `ecommerce.local` to the Minikube IP in your environment.

## Useful Kubernetes Commands

```bash
kubectl get all
kubectl describe deployment ecommerce-deployment
kubectl get pods -o wide
kubectl logs POD_NAME
kubectl rollout history deployment/ecommerce-deployment
kubectl rollout undo deployment/ecommerce-deployment
kubectl get hpa
kubectl get pvc
```

## Key Learning Outcomes

- Containerized application deployment.
- Kubernetes workload and networking management.
- Application configuration and secret management.
- Health monitoring and resource management.
- Scaling, self-healing, rolling updates, and rollbacks.
- Ingress-based application routing.
- Kubernetes troubleshooting using kubectl.

## Author

**Sabarish**

GitHub: https://github.com/Sabarish-pro
