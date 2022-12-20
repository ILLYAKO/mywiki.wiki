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

### 1.4. Kubernetes Cluster has Mater and Worker Nodes
> Kubernetes Cluster -> Node -> Pod -> Container<br/>

Node is a server (physical or cloud) that could be located in different places<br/>
Node inside Kubernetes Cluster<br/>
Pod inside Node<br/>
Container inside Pod<br/>

The Master Node has system pods that manage the worker nodes.<br/>
The worker Node has client containers.<br/>

Each Node (Master and Worker) has Kubernetes Services:<br/>
-kubelet<br/>
-kube-proxy responses for net communication inside the node and between nodes<br/>
-Container Runtime that is running the container inside each node<br/>

Master Node has:<br/>
-API Server that communicates with kubelet of each Node and manages Cluster by kubectl<br/>
-Scheduler that is responsible for planning and distribution of the load between different nodes in the cluster<br/>
-Kube Controller Manager that is responsible for Cluster what happened in the Cluster<br/>
-Cloud Controller Manager that is responsible for interaction with the cloud service provider where the nodes are stored<br/>
-etcd store all logs of Kubernetes Cluster<br/>
-DNS service for name resolution in Kubernetes Cluster<br/>

kubectl (kube control) is a Command Line Tool. it allows you to connect to a cluster and manage it remotely by HTTPS<br/>

## 2. Software
Required software:
- minikube creates a Kubernetes cluster with a single Node(Master and Worker)
- Virtual machine or Container Manager(VirtualBox*, VMware*, Docker, HYper-V*, Parallels) *-recommended
- kubectl remote control
- Visual Studio Code + Kubernetes extension

### 2.1. Installing kubectl with Chocolatey package manager https://kubernetes.io
https://kubernetes.io/docs/tasks/tools/
https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/#install-nonstandard-package-tools

#### 2.1.1. Open PowerShell as administrator and run
`> choco install kubernetes-cli`

#### 2.1.2. Check version
`> kubectl version --client`<br/>
output<br/>
`Client Version: version.Info{Major:"1", Minor:"26",....`

### 2.2. [Install Hyper-V](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)
https://www.youtube.com/watch?v=FaytvySV04s

#### 2.2.1. Check Windows version
`winver`
#### 2.2.2. Open CMD
`systeminfo`
Hyper-V Requirements

#### 2.2.3. Create batch file, save as hyper-v.bat, right-click run as administrator, and restart
```
pushd "%~dp0"
dir /b %SystemRoot%\servicing\Packages\*Hyper-V*.mum >hyper-v.txt
for /f %%i in ('findstr /i . hyper-v.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
del hyper-v.txt
Dism /online /enable-feature /featurename:Microsoft-Hyper-V -All /LimitAccess /ALL
pause
```
### 2.3. Installing minikube
https://minikube.sigs.k8s.io/docs/start/

#### 2.3.1. Open PowerShell as administrator and run
`> choco install minikube`

#### 2.3.2. Check version
`> minikube version`<br/>
output:<br/>
`minikube version: v1.28.0`<br/>

#### 2.3.3. Help command
`> minikube help`<br/>

## 3. Kubernetes

## 3.1. Kubernetes Cluster
### 3.1.1. Check the current status of the Kubernetes Cluster before
`minikube status`<br/>

### 3.1.2. Create Kubernetes Cluster with driver Hyper-V (create docker container inside Cluster, create cluster inside a virtual machine
)<br/>
`minikube start --driver=hyperv`<br/>

### 3.1.3. Check the current status of the Kubernetes Cluster after
`minikube status`<br/>
Normal Status:<br/>
```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```
### 3.1.4. SSH connection
#### 3.1.4.1.  Check Cluster IP to see which IP address was assigned to a virtual machine that is running our Kubernetes node<br/>
`minikube ip`<br/>
172.25.93.255<br/>

#### 3.1.4.2. SSH is a standard protocol for the management of any servers (including remote servers)<br/>
But Minikube also provides command to SSH into the local minikube node **minikube ssh**<br/>
If you set **--driver=docker** you should use **minikube ssh** because _ssh docker@minikube IP_ will not work.<br/>

#### 3.1.4.3. SSH connection<br/>
`ssh docker@172.25.93.255`<br/>
default username: docker<br/>
default password: tcuser<br/>

#### 3.1.4.4. Check the running docker container in the SSH tunnel to cluster (Docker is default container runner)
`$ docker ps`

Optional Note:<br/>
Minikube also provides kubectl tool and you could run commands for example like this<br/>
`minikube kubectl --cluster -info`<br/>

#### 3.1.4.5. Close SSH connection 
`exit`

#### 3.1.5. Check cluster into
`kubectl cluster-info`

#### 3.1.6. See Node in Cluster
`kubectl get nodes`

#### 3.1.7. See pods (in default namespace)(The pods will be created in default namespaces)
`kubectl get pods`

#### 3.1.8. See namespaces
`kubectl get namespaces`

#### 3.1.9. See pods in the specific namespace
`kubectl get pods --namespace=kube-system`<br/>40:30






