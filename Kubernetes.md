# Kubernetes (K8S)
>https://github.com/ILLYAKO/kubernetes-nodejs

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

![Kubernetes Pod Anotomy](https://user-images.githubusercontent.com/37854950/208770787-e2fdd4f2-ce57-4aed-b370-00b7f6398c9d.PNG)

### 1.4. Kubernetes Cluster has Mater and Worker Nodes
> Kubernetes Cluster -> Node -> Pod -> Container<br/>

![Kubernetes Cluster](https://user-images.githubusercontent.com/37854950/208770855-454ba156-d8de-4297-a91a-3ad9a398a9b0.PNG)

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

![Kubernetes Services](https://user-images.githubusercontent.com/37854950/208770439-7a93e763-16a1-41d7-81e6-f81cd2ee2972.PNG)


**kubectl** (kube control) is a Command Line Tool. it allows you to connect to a cluster and manage it remotely by HTTPS<br/>

![Kubernetes Cluster Management](https://user-images.githubusercontent.com/37854950/208770967-4873c721-0ca2-41bd-8b66-69278de1634d.PNG)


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
>A Kubernetes cluster can be deployed on either physical or virtual machines. To get started with Kubernetes development, you can use Minikube. Minikube is a lightweight Kubernetes implementation that creates a VM on your local machine and deploys a simple cluster containing only one node. Minikube is available for Linux, macOS, and Windows systems. The Minikube CLI provides basic bootstrapping operations for working with your cluster, including start, stop, status, and delete.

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

### 3.1.2. Create Kubernetes Cluster with driver Hyper-V (create docker container inside Cluster, create cluster inside a virtual machine. Creating a virtual machine(cluster) 'minikube' with help of Hyper-V.
)<br/>
`minikube start --driver=hyperv`<br/>
minikube start --vm-driver hyperv -v 7 --alsologtostderr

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
#### 3.1.6.1. See nodes usage
`kubectl top nodes`

#### 3.1.7. See pods (in default namespace)(The pods will be created in default namespaces)
`kubectl get pods`

#### 3.1.7.1. See pods with details
`kubectl get pods -owide`

#### 3.1.7.2. See pods usage
`kubectl top pods`

#### 3.1.7.2. See pods in the kube-system
`kubectl -n kube-system get pods`
 


#### 3.1.8. See namespaces
`kubectl get namespaces`

#### 3.1.9. See pods in the specific namespace
`kubectl get pods --namespace=kube-system`<br/>

#### 3.1.10. Create pods<br/>
The docker image will be pulled and the docker container will be created inside the pod.<br/>
The name of the Pod doesn't have to match with image name <br/>
>kubectl run <pod_name> --image=<docker_image><br/>
`kubectl run nginx --image=nginx`<br/>
output: pod/nginx created<br/>

#### 3.1.11. check pods<br/>
`kubectl get pods`<br/>

#### 3.1.12. Get details of the pod<br/>
>kubectl describe pod <pod_name><br/>
`kubectl describe pod nginx`<br/>

#### 3.1.13. SSH connection to Node<br/>
`ssh docker@172.25.93.255`<br/>

#### 3.1.14. Check Docker Container and filter with 'nginx'<br/>
`docker ps | grep nginx`<br/>
There are two containers one is for nginx and the second is for post-container. the post-container is required to keep the name of the pod.<br/> 

#### 3.1.15. Connect to the container by id sh-executable
> docker exec -it <container_id> sh <br/>

`$ docker exec -it 0d1d403ea8af sh`

#### 3.1.16. Check the container hostname
`# hostname` output: nginx

#### 3.1.17. Check IP address of container
`# hostname -i`

#### 3.1.18. Connect to web server nginx inside of this container
`# curl 172.17.0.3` output HTML ```<title>Welcome to nginx!</title>```
`# exit`
`$ exit`

#### 3.1.19. Find IP address of pod
`kubectl get pods -o wide`
If there are several containers in the Pod -they share the same IP address

#### 3.1.20. Delete pod
> kubectl delete pod <pod_name>
`kubectl delete pod nginx`  output: pod 'nginx' deleted
`kubectl get pods` output: No resources found in default namespace.

### Alias
Linux 
`alias k="kubectl"`<br/>
Powershell 
`Set-Alias -Name k -Value kubectl`

## 3.2. Creating and exploring Deployment
> A Kubernetes Deployment tells Kubernetes how to create or modify instances of the pods that hold a containerized application. Deployments can help to efficiently scale the number of replica pods, enable the rollout of updated code in a controlled manner, or roll back to an earlier deployment version if necessary.

### 3.2.1. Kubectl create deployment <deployment_name> --image=<image_name>
`kubectl create deployment nginx-deployment --image=nginx` output:deployment.apps/nginx-deployment created

#### 3.2.1.1. See deployments
`kubectl get deployments`  output: nginx-deployment

#### 3.2.1.2. See pods
`kubectl get pods` output: nginx-deployment-5fbdf85c67-vsjvz
this pod is managed by deployments

#### 3.2.1.3. See details of deployments
`kubectl describe deployment nginx-deployment`<br/>
The connection between deployment and pods through the deployment-selector to pod-label<br/>
The Replicaset manages all pods related to the deployment<br/>
The Events id "ScalingReplicaSet"<br/>
NewReplicaSet:   nginx-deployment-5fbdf85c67 (1/1 replicas created)

#### 3.2.1.4. See kubectl get pods
`kubectl get pods` output: nginx-deployment-5fbdf85c67-vsjvz<br/>
the pod prefix is equal to ReplicaSet<br/>

#### 3.2.1.5. Pods details
`kubectl describe pod <pod_name>`<br/>
`kubectl describe pod nginx-deployment-5fbdf85c67-vsjvz`

### 3.2.2. Scale the deployment replicas=5
`kubectl scale deployment <deployment_name> --replicas=<requered_number>`<br/>
`kubectl scale deployment nginx-deployment --replicas=5` output:deployment.apps/nginx-deployment scaled

#### 3.2.2.1. Check pods
`kubectl get pods`<br/>
Replica name: nginx-deployment-5fbdf85c67<br/>
Pod name    : nginx-deployment-5fbdf85c67-9hv28<br/>

`kubectl get pods -o wide`

#### 3.2.2.2. Scale the deployment replicas=3

#### 3.2.2.3. SSH connection to Node
`minikube ip`<br/>
`ssh docker@172.25.93.255`<br/>
Connect to pod from the node<br/>
`curl 172.17.0.5`<br/>
`exit`<br/>
the pod IP is dynamic and changed each time when pod is created.

## 3.3. Create Kubernetes Services
>Kubernetes services connect a set of pods to an abstracted service name and IP address. Services provide discovery and routing between pods.

Cluster IP is connected to a specific deployment.<br/>
The external IP address of the node<br/>
Load Balancer IP - from a cloud provider<br/>
`kubectl get deploy` = `kubectl get deployment`<br/>

### 3.3.1. Expose container port
> kubectl expose deployment <deployment_name> --port=<deployment_external_port> --target-port=<container_port>

`kubectl expose deployment nginx-deployment --port=8080 --target-port=80` output:service/nginx-deployment exposed<br/>
the default port of the nginx server is 80

### 3.3.2. List of the services
`kubectl get services` or `kubectl get svc`<br/>
"kubernetes service" is defaulted system service<br/>
"nginx service" is a new service and has a virtual IP address created by Kubernetes which use to connect to any of the pods. Cluster IP allows connecting to any pod from inside the cluster only.<br/>

### 3.3.3. Get Cluster IP from the inner node
`ssh docker@172.25.93.255`<br/>
`curl 10.97.156.151:8080` output: HTML `<h1>Welcome to nginx!</h1>`<br/>
`exit`<br/>
> curl <cluster_ip>:<explosed_port>

### 3.3.4. Describe the service
`kubectl get svc`<br/>
`kubectl describe service nginx-deployment`<br/>
```
Name:              nginx-deployment
Namespace:         default
Labels:            app=nginx-deployment
Annotations:       <none>
Selector:          app=nginx-deployment
Type:              ClusterIP
IP Family Policy:  SingleStack
IP Families:       IPv4
IP:                10.97.156.151
IPs:               10.97.156.151
Port:              <unset>  8080/TCP
TargetPort:        80/TCP
Endpoints:         172.17.0.3:80,172.17.0.5:80,172.17.0.7:80
```

#### 3.3.4.1. Delete deployment
`kubectl delete deployment nginx-deployment`

#### 3.3.4.2. Delete Service
`kubectl delete service nginx-deployment`

#### 3.3.4.3. See deployments and services
`kubectl get deploy`<br/>
`kubectl get services`

# 4. Creating Nodejs web application 
>https://github.com/ILLYAKO/kubernetes-nodejs

### 4.0.1. Install Docker Extention and Kubernetes Extention on VS Code
### 4.0.2. Run Docker Desktop
### 4.0.3. Create DockerHub account https://hub.docker.com/Create DockerHub account https://hub.docker.com/
#### 4.0.3.1. Remote DocherHub repository https://hub.docker.com/repositories/illyako

## 4.1. Create directory kubernets-nodejs/k8s-web-hello and npm init
`mkdir kubernets-nodejs/k8s-web-hello`<br/>
`cd kubernets-nodejs/k8s-web-hello`<br/>
`npm init -y`

## 4.2. Install express
`npm install express`<br/>
delete directory node-modules
~~delete directory kubernetes-notejs/k8s-web-hello~~

## 4.3. Modify package.json and Add script
```js
...
  "scripts": {
    "start": "node index.mjs"
  },
...
```

## 4.4. Create file index.mjs (ex6 syntax)
```
import express from 'express'
import os from 'os'

const app = express()
const PORT = 3000

app.get("/", (req, res) => {
  const helloMessage = `VERSION 2: Hello from the ${os.hostname()}`
  console.log(helloMessage)
  res.send(helloMessage)
})

app.listen(PORT, () => {
  console.log(`Web server is listening at port ${PORT}`)
})
```

## 4.5. Create the kubernetes-notejs/k8s-web-hello/Dockerfile
```docker
FROM node:alpine

WORKDIR /app

EXPOSE 3000

COPY package.json package-lock.json ./

RUN npm install

COPY . ./

CMD ["npm", "start"]

```

## 4.6. Build a custom image for application
`cd .\k8s-web-hello\`<br/>
`docker build . -t illyako/k8s-web-hello`<br/>
>docker build . -t <dockerhube_account_name>/<repository_name><br/>

### 4.6.1. See images in local repository
`docker images | grep k8s-web`

## 4.7. Push image to dockerhub
`docker login`<br/>
`docker push illyako/k8s-web-hello`<br/>
>docker push <dockerhube_account_name>/<repository_name><br/>

### 4.7.1. Remote DocherHub repository
https://hub.docker.com/repositories/illyako

## 4.8. Create Kubernetes deployment on the DockerHube images
`kubectl get deploy`<br/>
`kubectl get services`<br/>
`kubectl create deployment k8s-web-hello --image=illyako/k8s-web-hello` output: deployment.apps/k8s-web-hello created<br/>
>kubectl create deployment <deploymetn_name> --image=<dockerhube_account_name>/<repository_name><br/>

### 4.8.1. See pods
`kubectl get pods`

## 4.9. Create service, Expose and create Cluster IP 
`kubectl expose deployment k8s-web-hello --port=3000` output: "service/k8s-web-hello exposed"<br/>
Port 3000 is a port of the NodeJs server

### 4.9.1. Check services
`kubectl get svc`

## 4.10. Create SSH tunnel to minikube node and Connect to Cluster IP
`minikube ip`<br/>
`ssh docker@172.25.93.255`<br/>
`curl 10.107.250.45:3000`<br/>
> curl <cluster_ip><br/>

## 4.11. Scale the Deployment (4 pods)
`kubectl get deploy`<br/>
`kubectl scale deployment k8s-web-hello --replicas=4`<br/>
`kubectl get pods -o wide`<br/>

### 4.11.1. Check Cluster IP
`kubectl get svc`

### 4.11.2. Connect to Cluster IP many times with SSH tunnel and observe the different pods' id
`curl 10.107.250.45:3000; echo`<br/>
output:<br/>
Hello from the k8s-web-hello-dcc56d869-vtjjf<br/>
Hello from the k8s-web-hello-dcc56d869-n9hvt<br/>
Hello from the k8s-web-hello-dcc56d869-z2zw9<br/>

## 4.11. Modify Service Type (ClusterIP(default), ExternalName, NodePort, LoadBalancer)
### 4.11.1. Delete old service<br/>
`kubectl delete svc k8s-web-hello`<br/>
`kubectl get svc`<br/>

### 4.11.2. Crete NodePort Service makes access available to inner pods. 
`kubectl expose deployment k8s-web-hello --type=NodePort --port=3000`<br/>
`kubectl get svc`<br/>
output:<br/>
```
NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
k8s-web-hello   NodePort    10.96.44.253   <none>        3000:32137/TCP   2m52s
```
`minikube ip` output:172.25.93.255

### 4.11.3. Go to browser address 172.25.93.255:32137 output: "Hello from the k8s-web-hello-dcc56d869-z2zw9"
<node_ip>:<pandom_generated_port_in_service>

### 4.11.4. Get a connection with minikube service
`minikube service k8s-web-hello`
the new tab in the browser is opened and there is a node server respond 

### 4.11.5. Show URL
`minikube service k8s-web-hello --url`

## 4.12. Create LoadBalancer

### 4.12.1. Delete existing service `kubectl delete svc k8s-web-hello`
 `kubectl get svc`

### 4.12.2. Create service type=LoadBalancer
`kubectl expose deployment k8s-web-hello --type=LoadBalancer --port=3000`<br/> 
`kubectl get svc`

### 4.12.3. Get a connection with minikube service
`minikube service k8s-web-hello`<br/>
the new tab in the browser is opened and there is a node server respond

### 4.12.4. Details:
`kubectl get svc`<br/>
`kubectl get deploy`<br/>
`kubectl describe deploy k8s-web-hello`<br/>
>StrategyType: RollingUpdate means that new pods will be created when old pods are running

## 4.13. Modify file index.mjs

### 4.13.1. Build new image
`docker build . -t illyako/k8s-web-hello:2.0.0`

### 4.13.2. Push the image to Dockerhub
`docker push illyako/k8s-web-hello:2.0.0`

### 4.13.3. Set a new image for deployment
`kubectl set image deployment k8s-web-hello k8s-web-hello=illyako/k8s-web-hello:2.0.0`

### 4.13.4. See the status of updates
`kubectl rollout status deploy k8s-web-hello`

### 4.13.5. Check the pods
`kubectl get pods`

### 4.13.6. See changes
`kubectl get svc`
`minikube service k8s-web-hello`

## 4.14. Roll back the image, change the tag
`kubectl set image deployment k8s-web-hello k8s-web-hello=illyako/k8s-web-hello`

### 4.14.1. See the status of updates
`kubectl rollout status deploy k8s-web-hello`

### 4.14.2. Check the pods
`kubectl get pods`

## 4.15. If the pod is deleted a new pod will be created automatically
`kubectl delete pod <pod_name>`

## 4.16. Kubernetes dashboards
`minikube dashboard`

# 5. Declarative approach

### 5.0. Delete all in the namespace (deployments, services, pods)(Kubernetes Service was deleted but after that, it was recreated)
`kubectl delete all --all`

## 5.1. Create deployment.yaml (https://kubernetes.io/docs/reference/kubernetes-api/)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: k8s-web-hello
spec:
  replicas: 5
  selector:
    matchLabels:
      app: k8s-web-hello
  template:
    metadata:
      labels:
        app: k8s-web-hello
    spec:
      containers:
      - name: k8s-web-hello
        image: illyako/k8s-web-hello
        resources:
          limits:
            memory: "128Mi"
            cpu: "250m"
        ports:
        - containerPort: 3000

```

## 5.2. Apply deployment
`cd kubernetes-nodejs`
`kubectl apply -f deployment.yaml`

### 5.2.1. See deployments
`kubectl get deploy`

## 5.3. Create service.yaml 
```yaml
apiVersion: v1
kind: Service
metadata:
  name: k8s-web-hello
spec:
  type: LoadBalancer
  selector:
    app: k8s-web-hello
  ports:
  - port: 3030
    targetPort: 3000
```

### 5.3.1. Apply services
`cd kubernetes-nodejs`<br/>
`kubectl apply -f service.yaml`<br/>
`kubectl get svc`<br/>

### 5.3.2. Check service
`minikube service k8s-web-hello`

### 5.3.3. Delete deploy and service
`kubectl delete -f deployment.yaml -f service.yaml`<br/>
`kubectl get deployment`<br/>
`kubectl get service`<br/>

# 6. Create two deployments and connect them

![two deployments](https://user-images.githubusercontent.com/37854950/209232454-d0f12c86-b91e-4122-9897-a35bcefd306e.PNG)

## 6.1. Connection from one service to other in index.mjs 
```js
...
app.get("/nginx", async (req, res) => {
  const url = 'http://nginx'  // connection to nginx service
  const response = await fetch(url);
  const body = await response.text();
  res.send(body)
})
...
```

## 6.2. Create a new folder k8s-web-to-nginx
`cd k8s-web-to-nginx`<br/>
`npm install node-fetch` // install nodejs package<br/>
delete directory node-modules<br/>

## 6.3. Build Docker Image
`cd k8s-web-to-nginx`<br/>
`docker build . -t illyako/k8s-web-to-nginx`<br/>

## 6.4. Push to DockerHub
`docker push illyako/k8s-web-to-nginx`

## 6.5. Combine Custom Deployment and Service in one file k8s-web-to-nginx.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: k8s-web-to-nginx
spec:
  type: LoadBalancer
  selector:
    app: k8s-web-to-nginx
  ports:
  - port: 3333
    targetPort: 3000
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: k8s-web-to-nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: k8s-web-to-nginx
  template:
    metadata:
      labels:
        app: k8s-web-to-nginx
    spec:
      containers:
      - name: k8s-web-to-nginx
        image: bstashchuk/k8s-web-to-nginx
        resources:
          limits:
            memory: "128Mi"
            cpu: "250m"
        ports:
        - containerPort: 3000
```

## 6.6. Create service and deployment YAML file for nginx
```yaml 
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  selector:
    app: nginx
  ports:
  - port: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 5
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        resources:
          limits:
            memory: "128Mi"
            cpu: "125m"
        ports:
        - containerPort: 80
```

## 6.7. Apply deploy and service
`cd kubernetes-nodejs`<br/>
`kubectl apply -f k8s-web-to-nginx.yaml -f nginx.yaml`

### 6.7.1. See deployments and service
`kubectl get deploy`<br/>
`kubectl get svc`

### 6.7.2. Edit deploy
`kubectl edit deploy <deployment_name>`

### 6.7.3. Verify the connection between deployments
get URL<br/>
`minikube service k8s-web-to-nginx`

## 6.8. Connect to URL/nginx
connection from one service to other in index.mjs BY NAME OF the SERVICE 
```js
...
app.get("/nginx", async (req, res) => {
  const url = 'http://nginx'  // connection to nginx service
  const response = await fetch(url);
  const body = await response.text();
  res.send(body)
})
...
```

## 6.9. Kubernetes DNS
`kubectl get pods`

## 6.10. Kubectl exec command can take any pod and execute commands inside the container
`kubectl exec k8s-web-to-nginx-6ffcdb76-g6vr7 -- nslookup nginx`<br/>
>kubectl exec <pod_name> -- nslookup <server_name><br/>
We try to resolve the nginx name from inside the container. The DNS server gives the IP address of nginx<br/>

### 6.10.1. See service
`kubectl get svc`<br/>
there is a server IP which is like from the exec command

### 6.10.2. Connect to the nginx server and return root page
`kubectl exec k8s-web-to-nginx-6ffcdb76-g6vr7 -- wget -qO- http://nginx`<br/>
output: Html <h1>Welcome to nginx!</h1>

### 6.10.3. Delete apps
`kubectl delete -f nginx.yaml -f k8s-web-to-nginx.yaml`<br/>
output:<br/>
service "nginx" deleted<br/>
deployment.apps "nginx" deleted<br/>
service "k8s-web-to-nginx" deleted<br/>
deployment.apps "k8s-web-to-nginx" deleted

# 7. Change Container Runtime to Cri-o

### 7.0. Delete minikube
`minikube status`<br/>
`minikube stop`<br/>
`minikube delete`

## 7.1. Create minikube Cluster
`minikube start --driver=hyperv --container-runtime=cri-o`<br/>
`minikube status`

## 7.2. SSH Tunel to Cluster
`minikube ip` output: 172.25.84.144<br/>
`ssh docker@172.25.84.144`<br/>
>ssh docker@<cluster_ip>

### 7.2.1. Inside minikube
`docker ps` output: "Cannot connect to the Docker daemon"

### 7.2.2. Check cri-o container
`sudo crictl ps`

## 7.3. Deploy the application using CRI-O container

### 7.3.1. Apply YAML configuration
In VS-Code terminal<br/>
`kubectl apply -f k8s-web-to-nginx.yaml -f nginx.yaml`

### 7.3.2. Check status
`kubectl get deploy`
`kubectl get svc`
`kubectl get pods`

### 7.3.3. Check service
`minikube service <service_name>`
`minikube service k8s-web-to-nginx`

***

# 8. Deploy Kubernetes on AWS - ES2
https://youtu.be/vpEDUmt_WKA

The virtual machine on AWS-ES2<br/>
KUBEADM 

## 8.1.  AWS Management Console
EC2->Instanses->Lanche Instanses->Choose an Amazon Machine Image(AMI)->Ubuntu Server->Choose Instace Type->t3.micro->Number of Instances 3 ->Default setting-> Configure Security Group->Create a new key pair->Launch Instances<br/>
Security Group->Edit inbound rules->add SSH<br/>
Instances->rename instances(Master, Worker-1, Worker-2)

Steps and Commands:

(This assumes you have 3 servers up and running)

1. On each server, install Docker
(Installation guide: [https://docs.docker.com/engine/instal...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqblQwbWhRVDhnSXMtUEpsMlowbUNQUjNqVC1Td3xBQ3Jtc0tuMEFXQ2hGejBuNGRsWEtYa0lMOHg5RzhYWG8tQWxlVzVzLVdWS2pxUjVRUWFOZ0pzTTJsdjhyZU9menByX1N5LVBXUmlSNVhVRkxSLURsdGthNEpMRzBlck1BSFd1eVhCOVFOeW05Qmt0OW5QNl9BVQ&q=https%3A%2F%2Fdocs.docker.com%2Fengine%2Finstall%2Fubuntu%2F&v=vpEDUmt_WKA))
curl -fsSL [https://download.docker.com/linux/ubu...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbGtWbHR1bUFfRVpPUjEtbk9tc0hTSmVPNnVuZ3xBQ3Jtc0ttYjFhNTdlUmwxWHM0OFN5TjF2Q1VYVDhSRzVxVW9HeFFObUlFclhRRUp1eVYwekFFYjMzejZMMjZpdmdyUHJRX1hHZnE0UG4xTEhUV3d0Nzd0dU1wQzN3dTZpSjJxZDdKTEw2MEpiMWxqOUU1bkEzTQ&q=https%3A%2F%2Fdownload.docker.com%2Flinux%2Fubuntu%2Fgpg&v=vpEDUmt_WKA) | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] [https://download.docker.com/linux/ubuntu](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbTkxRmZ3Y3ZXQXUzRHBMZE5BTVRyTzZnVklMZ3xBQ3Jtc0ttM21TQVpwU2s1LTRpNUtnUWw3akJPRUN3UjA3eHo4Z0J1OGxlU29YXzAzYWlFTTJERjZ5WHVsZGlkbGRITXBWN2d4WFlXZEluakpIaTJDV1JRejFjWWhHcFprYk5GeXdzZjFOQ3NkT0hTbGZ0OXJuTQ&q=https%3A%2F%2Fdownload.docker.com%2Flinux%2Fubuntu&v=vpEDUmt_WKA) $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install -y docker-ce

2. On each server, install kubernetes
(Installation guide: [https://kubernetes.io/docs/setup/prod...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbFZ2am1TdVJ0X1pFRC1YNmQ3LWVBYUNQRzB3UXxBQ3Jtc0ttYVJELTZ1bUk1bnNDdm90NXRKdzN2aFBneUlZMmx5TExuUGRqUHY1TUJBekZBQ1d6azJQeTJ6OGVVUzZ3V3g0VkpHWFkyM25laTRJT1RBdjRhcUoybHEwSmZ3akRtNmRZbzJtTmZnUG5wNy01M2Joaw&q=https%3A%2F%2Fkubernetes.io%2Fdocs%2Fsetup%2Fproduction-environment%2Ftools%2Fkubeadm%2Finstall-kubeadm%2F&v=vpEDUmt_WKA))
curl -s [https://packages.cloud.google.com/apt...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbTlSVGYybGxrZUlhcjFaeGhHZURfVHlKN0ZWUXxBQ3Jtc0tudkdaRmhzdDFQbWQxY05SVTZaWW1GVWZOaVpCamR0akIyQi1HMFZuNzlLT1F3LTNVdGEydEFMOGo5YlRMSE5NSHo5ZmJoUXFPV05mb2hXTWxmaUc0dTFPYV92VVJMU19LNFBuN2pNVGtJTG5zRGRqcw&q=https%3A%2F%2Fpackages.cloud.google.com%2Fapt%2Fdoc%2Fapt-key.gpg&v=vpEDUmt_WKA) | sudo apt-key add -
cat &lt&lt EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb [https://apt.kubernetes.io/](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbjZ1aUQ5UlplbU1iR0h1dlVpelVWYnpZQVdOQXxBQ3Jtc0tsWGtveHo3M2oySE5GWDZLMGFJZ2JweFVaVUlTRmNuaFhaMlNac205TWUtSDV2NldLSnVZNjlyYnJHaGNwOWtZa0gtTjdma2dGZ0lhaTVNeEpsbXdzMGVjdlZ1b1dZZzY2TmJuS0I1cjFldDM3T0gtaw&q=https%3A%2F%2Fapt.kubernetes.io%2F&v=vpEDUmt_WKA) kubernetes-xenial main
EOF
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl

3. On each server, enable the use of iptables 
echo "net.bridge.bridge-nf-call-iptables=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

4. On the Master server only, initialize the cluster
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

(After this command finishes, copy kubeadm join provided)

5. On the Master server only, set up the kubernetes configuration file for general usage
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

6. On the Master server only, apply a common networking plugin. In this case, Flannel
kubectl apply -f [https://raw.githubusercontent.com/cor...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbVEtWXZ5ekt3cUtkeGoyUDFZNkVWZnVYeEVoQXxBQ3Jtc0ttM2t1VVE0aWJmZGdmbFQxUC1Td1lmVm1lLWh3RXRHMU5fSEpSZ1JTRjhhZ3Mtemo2WWFRNS01WnppenFiRzdzU2huZFI0ZWl0VnlHR3RNcjRDYlA2c3V3Y09jRUo2NEhfMnlXSlFDMlRta1RfQmk1Zw&q=https%3A%2F%2Fraw.githubusercontent.com%2Fcoreos%2Fflannel%2Fmaster%2FDocumentation%2Fkube-flannel.yml&v=vpEDUmt_WKA)

7. On the Worker servers only, join them to the cluster using the command you copied earlier. 
kubeadm join 172.31.37.80:6443 --token ... --discovery-token-ca-cert-hash ...

And that's it! You should now have a working kubernetes cluster!


***

# 9. Deploy Kubernetes on Docker Desktop
https://docs.docker.com/desktop/kubernetes/

### 9.1 Enable Kubernetes
Docker Desktop->Setting->Kubernetes->check box Enable Kubernetes->Apply&restart<br/>
Context: docker-desktop
### 9.2 Check kubectl in wsl2-ubuntu
`kubectl get all`<br/>
output
```
NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   19m
```
### 9.3 Create deployment.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-deployment
  labels:
    app: orderlabel
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orderlabel
  template:
    metadata:
      labels:
        app: orderlabel
    spec:
      containers:
        - name: orderapi
          image: nginx
          resources:
            limits:
              memory: "128Mi"
              cpu: "500m"
          ports:
            - containerPort: 80
```
#### 9.3.1 Apply deployment
`kubectl apply -f deployment.yaml`
#### 9.3.2 Get the pods
`kubectl get pods`

### 9.4 Create service.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  selector:
    app: orderlabel
  type: LoadBalancer
  ports:
    - protocol: TCP
      port: 8083
      targetPort: 80

```
#### 9.4.1 Apply service
`kubectl apply -f service.yaml`
#### 9.4.2 Get services
`kubectl get services`
output
```
NAME            TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
kubernetes      ClusterIP      10.96.0.1        <none>        443/TCP          41m
order-service   LoadBalancer   10.103.199.240   localhost     8083:31371/TCP   82s
```
**External link <EXTERNAL-IP><PORT> localhost:8083**

### 9.5 Get all all
`kubectl get all`
