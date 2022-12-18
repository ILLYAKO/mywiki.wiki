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
> Pod is the smallest unit in the Kubernetes world<br/>

Pod has:<br/>
-Containers (one or more)(One container per pod is the most common use case)<br/>
-Shared Volumes<br/>
-Shared IP Address<br/>
The containers in the same pod share Volumes and IP address<br/>

### 1.3. Kubernetes Cluster
> Kubernetes Cluster -> Node -> Pod -> Container<br/>

Node is a server (physical or cloud) that could be located in different places<br/>
Node inside Kubernetes Cluster<br/>
Pod inside Node<br/>
Container inside Pod<br/>








 
