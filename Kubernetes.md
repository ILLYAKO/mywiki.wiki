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

#### 3.1.7. See pods (in default namespace)(The pods will be created in default namespaces)
`kubectl get pods`

#### 3.1.8. See namespaces
`kubectl get namespaces`

#### 3.1.9. See pods in the specific namespace
`kubectl get pods --namespace=kube-system`<br/>

#### Create pods<br/>
The docker image will be pulled and the docker container will be created inside the pod.<br/>
The name of the Pod doesn't have to match with image name <br/>
>kubectl run <pod_name> --image=<docker_image><br/>
`kubectl run nginx --image=nginx`<br/>
output: pod/nginx created<br/>

#### check pods<br/>
`kubectl get pods`<br/>

#### Get details of the pod<br/>
>kubectl describe pod <pod_name><br/>
`kubectl describe pod nginx`<br/>

#### SSH connection to Node<br/>
`ssh docker@172.25.93.255`<br/>

#### Check Docker Container and filter with 'nginx'<br/>
`docker ps | grep nginx`<br/>
There are two containers one is for nginx and the second is for post-container. the post-container is required to keep the name of the pod.<br/> 

#### Connect to the container by id sh-executable
> docker exec -it <container_id> sh <br/>

`$ docker exec -it 0d1d403ea8af sh`

#### Check the container hostname
`# hostname` output: nginx

#### Check IP address of container
`# hostname -i`

#### Connect to web server nginx inside of this container
`# curl 172.17.0.3` output HTML ```<title>Welcome to nginx!</title>```
`# exit`
`$ exit`

#### Find IP address of pod
`kubectl get pods -o wide`
If there are several containers in the Pod -they share the same IP address

#### Delete pod
> kubectl delete pod <pod_name>
`kubectl delete pod nginx`  output: pod 'nginx' deleted
`kubectl get pods` output: No resources found in default namespace.

# Alias
Linux 
`alias k="kubectl"`<br/>
Powershell 
`Set-Alias -Name k -Value kubectl`

#### creating and exploring Deployment
> A Kubernetes Deployment tells Kubernetes how to create or modify instances of the pods that hold a containerized application. Deployments can help to efficiently scale the number of replica pods, enable the rollout of updated code in a controlled manner, or roll back to an earlier deployment version if necessary.

kubectl create deployment <deployment_name> --image=<image_name>
`kubectl create deployment nginx-deployment --image=nginx` output:deployment.apps/nginx-deployment created

#### See deployments
`kubectl get deployments`  output: nginx-deployment

#### See pods
`kubectl get pods` output: nginx-deployment-5fbdf85c67-vsjvz
this pod is managed by deployments

#### See details of deployments
`kubectl describe deployment nginx-deployment`

The connection between deployment and pods through the deployment-selector to pod-label
The Replicaset manages all pods related to the deployment
The Events id "ScalingReplicaSet"

NewReplicaSet:   nginx-deployment-5fbdf85c67 (1/1 replicas created)

#### See kubectl get pods
`kubectl get pods` output: nginx-deployment-5fbdf85c67-vsjvz
the pod prefix is equal to ReplicaSet

#### pods details
> kubectl describe pod <pod_name><br/>

`kubectl describe pod nginx-deployment-5fbdf85c67-vsjvz`

#### Scale the deployment replicas=5
> kubectl scale deployment <deployment_name> --replicas=<requered_number>
`kubectl scale deployment nginx-deployment --replicas=5` output:deployment.apps/nginx-deployment scaled

Check pods
`kubectl get pods`
Replica name: nginx-deployment-5fbdf85c67
Pod name    : nginx-deployment-5fbdf85c67-9hv28

`kubectl get pods -o wide`

#### Scale the deployment replicas=3

#### SSH connection to Node
`minikube ip`
`ssh docker@172.25.93.255`
Connect to pod from the node
`curl 172.17.0.5`
`exit`
the pod IP is dynamic and changed each time when pod is created.

#### Create Kubernetes Services
Kubernetes services connect a set of pods to an abstracted service name and IP address. Services provide discovery and routing between pods.

Cluster IP is connected to a specific deployment.
The external IP address of the node
Load Balancer IP - from cloud provider
`kubectl get deploy` = `kubectl get deployment`

Expose container port
> kubectl expose deployment <deployment_name> --port=<deployment_external_port> --target-port=<container_port>

`kubectl expose deployment nginx-deployment --port=8080 --target-port=80` output:service/nginx-deployment exposed<br/>
the default port of the nginx server is 80

List of the services
`kubectl get services` or `kubectl get svc`
"kubernetes service" is defaulted system service
"nginx service" is a new service and has a virtual IP address created by Kubernetes which use to connect to any of the pods. Cluster IP allows connecting to any pod from inside the cluster only.

Get Cluster IP from the inner node
`ssh docker@172.25.93.255`
`curl 10.97.156.151:8080` output: HTML `<h1>Welcome to nginx!</h1>`
`exit`
> curl <cluster_ip>:<explosed_port>

Describe the service
`kubectl get svc`
`kubectl describe service nginx-deployment`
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

Delete deployment
`kubectl delete deployment nginx-deployment`
Delete Service
`kubectl delete service nginx-deployment`
See deployments and services
`kubectl get deploy`
`kubectl get services`

Creating Nodejs web application 
https://github.com/ILLYAKO/kubernetes-nodejs
Create directory kubernets-nodejs/k8s-web-hello
`mkdir kubernets-nodejs/k8s-web-hello`
`cd kubernets-nodejs/k8s-web-hello`
`npm init -y`
install express
`npm install express`
delete directory kubernetes-notejs/k8s-web-hello

modify package.json and Add script
```json
...
  "scripts": {
    "start": "node index.mjs"
  },
...
```



Create file index.mjs (ex6 syntax)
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

Install Docker Extention and Kubernetes Extention on VS Code

Run Docker Desktop

Create DockerHub account https://hub.docker.com/

Create the kubernetes-notejs/k8s-web-hello/Dockerfile
```docker
FROM node:alpine

WORKDIR /app

EXPOSE 3000

COPY package.json package-lock.json ./

RUN npm install

COPY . ./

CMD ["npm", "start"]

```

Build a custom image for application
`cd .\k8s-web-hello\`
`docker build . -t illyako/k8s-web-hello`
>docker build . -t <dockerhube_account_name>/<repository_name>

See images in local repository
`docker images | grep k8s-web`

Push image to dockerhub
`docker login`
`docker push illyako/k8s-web-hello`
>docker push <dockerhube_account_name>/<repository_name>

Remote DocherHub repository
https://hub.docker.com/repositories/illyako

Create Kubernetes deployment on the DockerHube images
`kubectl get deploy`
`kubectl get services`
`kubectl create deployment k8s-web-hello --image=illyako/k8s-web-hello` output: deployment.apps/k8s-web-hello created
>kubectl create deployment <deploymetn_name> --image=<dockerhube_account_name>/<repository_name>

See pods
`kubectl get pods`


Create service, Expose and create Cluster IP 
`kubectl expose deployment k8s-web-hello --port=3000` output: "service/k8s-web-hello exposed"
port 3000 is a port of the NodeJs server

Check services
`kubectl get svc`


Create SSH tunnel to minikube node and Connect to Cluster IP
`minikube ip`
`ssh docker@172.25.93.255`
`curl 10.107.250.45:3000`
> curl <cluster_ip>

Scale the Deployment (4 pods)
`kubectl get deploy`
`kubectl scale deployment k8s-web-hello --replicas=4`
`kubectl get pods -o wide`
Check Cluster IP
`kubectl get svc`
Connect to Cluster IP many times with SSH tunnel and observe the different pods' id
`curl 10.107.250.45:3000; echo`
output:
Hello from the k8s-web-hello-dcc56d869-vtjjf<br/>
Hello from the k8s-web-hello-dcc56d869-n9hvt<br/>
Hello from the k8s-web-hello-dcc56d869-z2zw9<br/>

Modify Service Type(ClusterIP(default), ExternalName, NodePort, LoadBalancer)
 Delete old service
`kubectl delete svc k8s-web-hello`
`kubectl get svc`

Crete NodePort Service makes access available to inner pods. 
`kubectl expose deployment k8s-web-hello --type=NodePort --port=3000`
`kubectl get svc`
output:
```
NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
k8s-web-hello   NodePort    10.96.44.253   <none>        3000:32137/TCP   2m52s
```
`minikube ip` output:172.25.93.255

Go to browser address 172.25.93.255:32137 output: "Hello from the k8s-web-hello-dcc56d869-z2zw9"
<node_ip>:<pandom_generated_port_in_service>

Get connection with minikube service
`minikube service k8s-web-hello`
the new tab in the browser is opened and there is a node server respond 

Show URL
`minikube service k8s-web-hello --url`

Create LoadBalancer
 Delete existing service `kubectl delete svc k8s-web-hello`
 `kubectl get svc`
Create service type=LoadBalancer
`kubectl expose deployment k8s-web-hello --type=LoadBalancer --port=3000` 
`kubectl get svc`
Get a connection with minikube service
`minikube service k8s-web-hello`
the new tab in the browser is opened and there is a node server respond

Details:
`kubectl get svc`
`kubectl get deploy`
`kubectl describe deploy k8s-web-hello`
>StrategyType: RollingUpdate is mean that new pods will be created when old pods are running

Modify file index.mjs
Build new image
`docker build . -t illyako/k8s-web-hello:2.0.0`
Push the image to Dockerhub
`docker push illyako/k8s-web-hello:2.0.0`

Set a new image for deployment
`kubectl set image deployment k8s-web-hello k8s-web-hello=illyako/k8s-web-hello:2.0.0`

See the status of updates
`kubectl rollout status deploy k8s-web-hello`
Check the pods
`kubectl get pods`

See changes
`kubectl get svc`
`minikube service k8s-web-hello`

Roll back the image, change the tag
`kubectl set image deployment k8s-web-hello k8s-web-hello=illyako/k8s-web-hello`
See the status of updates
`kubectl rollout status deploy k8s-web-hello`
Check the pods
`kubectl get pods`

If the pod is deleted a new pod will be created automatically
`kubectl delete pod <pod_name>`

Kubernetes dashboards
`minikube dashboard`

# Declarative approach

Delete all in the namespace (deployments, services, pods)(Kubernetes Service was deleted but after that, it was recreated)
`kubectl delete all --all`

Create deployment.yaml (https://kubernetes.io/docs/reference/kubernetes-api/)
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

Apply deployment
`cd kubernetes-nodejs`
`kubectl apply -f deployment.yaml`

see deployments
`kubectl get deploy`

Create service.yaml 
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
Apply services
`cd kubernetes-nodejs`
`kubectl apply -f service.yaml`
`kubectl get svc`
Check service
`minikube service k8s-web-hello`

Delete deploy and service
`kubectl delete -f deployment.yaml -f service.yaml`
`kubectl get deployment`
`kubectl get service`

# Create two deployments and connect them

![two deployments](https://user-images.githubusercontent.com/37854950/209232454-d0f12c86-b91e-4122-9897-a35bcefd306e.PNG)

connection from one service to other in index.mjs 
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

Create a new folder k8s-web-to-nginx
`cd k8s-web-to-nginx`
`npm install node-fetch` // install nodejs package
delete directory node-modules

Build Docker Image
`cd k8s-web-to-nginx`
`docker build . -t illyako/k8s-web-to-nginx`

Push to DockerHub
`docker push illyako/k8s-web-to-nginx`

Combine Custom Deployment and Service in one file k8s-web-to-nginx.yaml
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

Create service and deployment yaml file for nginx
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

Apply deploy and service
`cd kubernetes-nodejs`
`kubectl apply -f k8s-web-to-nginx.yaml -f nginx.yaml`

See deployments and service
`kubectl get deploy`
`kubectl get svc`

Verify the connection between deployments
get URL
`minikube service k8s-web-to-nginx`

Connect to URL/nginx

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
kubernetes DNS

`kubectl get pods`

Kubectl exec command cantake any pod and execute commands inside the container
`kubectl exec k8s-web-to-nginx-6ffcdb76-g6vr7 -- nslookup nginx`
>kubectl exec <pod_name> -- nslookup <server_name>
we try to resolve nginx name from inside the container. the DNS server gaves the IP address of nginx

`kubectl get svc`
there is a server IP which is like from exec command

Conect to nginx server and return root page
`kubectl exec k8s-web-to-nginx-6ffcdb76-g6vr7 -- wget -qO- http://nginx`
output: Html <h1>Welcome to nginx!</h1>

Delete apps
`kubectl delete -f nginx.yaml -f k8s-web-to-nginx.yaml`
output:
service "nginx" deleted
deployment.apps "nginx" deleted
service "k8s-web-to-nginx" deleted
deployment.apps "k8s-web-to-nginx" deleted














2:51:05




