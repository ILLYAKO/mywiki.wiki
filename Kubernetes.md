# Kubernetes (K8S)

Plan:
* Terminology and key features of the Kubernetes
* Create Kubernetes cluster locally
* Create and scale deployments
* Build custom Docler image and create deployment using published image
* Create services and deployments using YAML files
* Connect different deployments together
* Change container runtime from Docker to CRI-O

## 1. Terminology and key features of the Kubernetes
>Kubernetes is a container orchestration system

### 1.1. Kubernetes:
* Automatic deployment of the containerized application across different servers 
* Distribution of the load across multiple servers
* Auro_scaling of the deployed applications
* Monitoring and health checks of the containers
* Replacement of the failed containers

### 1.2. Kubernetes supports
Container runtimes:
- Docker
- CRI-O
- containerd

### 1.3. Pod
> Pod is the smallest unit in the Kubernetes world
Pod has:
-Containers (one or more)(One container per pod is the most common use case)
-Shared Volumes
-Shared IP Address
The containers in the same pod share Volumes and IP address







 
