# Jenkins
https://youtu.be/6YZvp2GwT0A

## 1. Jenkins Infrastructure - Master Server and Agents 
Master Server
-Controls Pipelines
-Schedules Builds
Agents/Minions
-Perform the Build

Workflow:
1. Commit Triggers Pipeline
2. Agent Selected based on Configured Labels
3. Agent Runs Build

Agent Types:
- Permanent Agents: Dedicated Servers for Running jobs
- Cloud Agents: Ephemeral/Dynamic Agents spun up on demand (Docker, Kubernetes)

Build Types:
- Freestyle Build
   - Simplest method to create a build
   - "Feels" like Shell Scripting
- Pipelines
  - Use theGroovy Syntax
  - Use Stages to break down Components of builds (clone, build, test, package, deploy)

## 2. Setting up Jenkins Docker Container
### 2.0. Create or clone the project
`git clone https://github.com/git_user_name/your_repo`
`cd your_repo`

### 2.1. Jenkins BlueOcean Docker Image
>Blue Ocean allows users to graphically create, visualize and diagnose CI/CD Pipelines

#### 2.1.1. Dockerfile
```dockerfile
FROM jenkins/jenkins:2.332.3-jdk11
USER root
RUN apt-get update && apt-get install -y lsb-release
RUN curl -fsSLo /usr/share/keyrings/docker-archive-keyring.asc \
  https://download.docker.com/linux/debian/gpg
RUN echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/usr/share/keyrings/docker-archive-keyring.asc] \
  https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list
RUN apt-get update && apt-get install -y docker-ce-cli
USER jenkins
RUN jenkins-plugin-cli --plugins "blueocean:1.25.3 docker-workflow:1.28"
```

#### 2.1.2. Build Jenkins BlueOcean Docker Image
```
docker build -t myjenkins-blueocean:2.332.3-1 .
```

### 2.2. Create network 'jenkins'
```
docker network create jenkins
```
#### 2.2.1 Verify docker networks
`docker network ls'

### 2.3. Run Docker Container
#### 2.3.1. MacOS / Linux
```
docker run --name jenkins-blueocean --restart=on-failure --detach \
  --network jenkins --env DOCKER_HOST=tcp://docker:2376 \
  --env DOCKER_CERT_PATH=/certs/client --env DOCKER_TLS_VERIFY=1 \
  --publish 8080:8080 --publish 50000:50000 \
  --volume jenkins-data:/var/jenkins_home \
  --volume jenkins-docker-certs:/certs/client:ro \
  myjenkins-blueocean:2.332.3-1
```

#### 2.3.2. Windows
```
docker run --name jenkins-blueocean --restart=on-failure --detach `
  --network jenkins --env DOCKER_HOST=tcp://docker:2376 `
  --env DOCKER_CERT_PATH=/certs/client --env DOCKER_TLS_VERIFY=1 `
  --volume jenkins-data:/var/jenkins_home `
  --volume jenkins-docker-certs:/certs/client:ro `
  --publish 8080:8080 --publish 50000:50000 myjenkins-blueocean:2.332.3-1
```
#### 2.3.1 Verify Running Docker Container
`docker ps`

### 2.4. Get Password
```
docker exec jenkins-blueocean cat /var/jenkins_home/secrets/initialAdminPassword
```
and put in the password field in localhost:8080

### 2.5. Connect to Jenkins
```
https://localhost:8080/
```
#### 2.5.1. Install suggested plugins

#### 2.5.2. Create the First Admin User
Illya 1234 Illya K my@email.com Jenkins URL http://localhost:8080/ Save and Finish

## 3. Create New Item `my_first_job` in Jenkins
Freestyle project<br/>
name my_first_job<br/>

### 3.1. Simple Build 
Dashboard->my_first_job->Configure->General->Build->Add build step->Execute shell<br/>
`echo "Hello world!!!"`<br/>
->Save ->Build Now<br/>
Output:<br/>
+ echo Hello world!!!   // command<br/>
Hello world!!!          // result<br/>

### 3.2. List of available environment variables
Dashboard->my_first_job->Configure->General->Build->See [the list of available environment variables](http://localhost:8080/env-vars.html)<br/>
`echo "The build ID of this job is ${BUILD_ID}"`<br/>
`echo "The built URL is ${BUILD_URL}"`<br/>
->Save ->Build Now<br/>

### 3.3. Create the file
Dashboard->my_first_job->Configure->General->Build->Add build step->Execute shell<br/>
`ls -ltr`<br/>
`echo "1234" > test.txt`<br/>
`ls -ltr`<br/>
->Save ->Build Now<br/>
There is a file in Dashboard->my_first_job->Workspace<br/>

### 3.4. Delete Workspace<br/>
Dashboard->my_first_job->Configure->Build Triggers-> Build Environment-> Delete workspace before build starts<br/>
->Save ->Build Now<br/>

## 4. Jenkins file structure in the Docker container
Terminal WSL->Ubuntu<br/>
`docker exec -it jenkins-blueocean bash`<br/>
`pwd`<br/>
`cd /var/jenkins_home`<br/>
`ls -ltra`<br/>
`cd workspace/my_first_job`<br/>

## 5. Create New Item `my_python_job`
Freestyle project<br/>
name my_python_job<br/>

### 5.1. Source Code Management
Dashboard->my_python_job->Configure->Source Code Management->Git->Repository URL<br/>
`https://github.com/ILLYAKO/jenkins-journey.git`<br/>
if the repository is private the credentials should be added<br/>

### 5.2. Execute shell 
Dashboard->my_first_job->Configure->General->Build->Add build step->Execute shell<br/>
`python3 helloworld.py`<br/>
->Save ->Build Now<br/>
Output:<br/>
+ python3 helloworld.py   // command<br/>
Hello world          // result<br/>

## 6. Docker Cloud Agent
Dashboard->Manage Jenkins->Manage Nodes and Clouds-> Configure Cloud-> Go to plugin manager->Install Docker(Cloud Providers)->Download now and install after restart->Restart Jenkins checkbox-> wait for restart-><br/>
Dashboard->Manage Jenkins->Go to plugin manager->Installed->4 installed docker plugins -><br/>
Run Docker Desktop<br/>
Dashboard->Manage Nodes and Clouds-> Configure Cloud-> Add a new cloud-> Docker->Docker Cloud Details->S
New node configure the permanent agent to Jenkins(deprecated way)

## 7. Jenkins Agent using Desktop Docker
Installation Reference: https://www.jenkins.io/doc/book/installing/docker/<br/>

### 7.1. Launch a container running the alpine socad image
alpine/socat container to forward traffic from Jenkins to Docker Desktop on Host Machine<br/>
https://stackoverflow.com/questions/47709208/how-to-find-docker-host-uri-to-be-used-in-jenkins-docker-plugin<br/>
`docker run -d --restart=always -p 127.0.0.1:2376:2375 --network jenkins -v /var/run/docker.sock:/var/run/docker.sock alpine/socat tcp-listen:2375,fork,reuseaddr unix-connect:/var/run/docker.sock`<br/>
`docker ps`<br/>
`docker inspect <container_id> | grep IPAddress` // Docker Host URI<br/>
### 7.2. Add Docker Host URI from 'docker.sock' container and port 2375
`tcp://172.21.0.2:2375`
### 7.3. Tick Enabled checkbox
### 7.4. Test connection and return version and Save
### 7.5. Create a Docker Agent template
Dashboard->Manage Jenkins->Manage Nodes and Clouds->Configure Clouds->Docker Agent Templates<br/>
Labels: docker-agent-alpine  // which agent should run the build<br/>
Enabled<br/>
Name: docker-agent-alpine // is the same as a Label<br/>
Docker image: jenkins/agent:alpine-jdk11  // from docker hub or private repository in Registry Authentication... <br/>
Container settings... is default<br/>
Instance Capacity: 2 // maximum number of container<br/>
Remote File System Root: /home/jenkins    // Jenkins working directory<br/>
...<br/>
Save<br/>
### 7.5.1. Using Labels to restrict Jobs to Agents
Dashboard->my_first_job->Configure->General->Restrict where this project can be run->Label Expression->docker-agent-alpine 
Save-> Build Now
### 7.6. Create a Docker Agent template for Python
Dashboard->Manage Jenkins->Manage Nodes and Clouds->Configure Clouds->Docker Agent Templates-> Add Docker Template<br/>
Labels: docker-agent-python<br/>
Enabled<br/>
Name: docker-agent-python <br/>
Docker image: devopsjourney1/myjenkinsagents:python<br/>
Container settings... is default<br/>
Instance Capacity: 2<br/>
Remote File System Root: /home/jenkins<br/>
...<br/>
Save<br/>
Docker image: devopsjourney1/myjenkinsagents:python<br/>
```docker
FROM jenkins/agent:alpine-jdk11
USER root
RUN apk add python3
RUN apk add py3-pip
USER jenkins
```
#### 7.6.1. Using Labels to restrict Jobs to Agents
Dashboard->my_python_job->Configure->General->Restrict where this project can be run->Label Expression->docker-agent-python 
Save-> Build Now

## 8. Setting Builds to be automatically triggered on commits 
Jenkins will monitor the git repository
Dashboard->my_python_job->Configure->Source Code Management->Build Triggers->Poll SCM
`*/5****` // every 5 minute
Save

## 9. CI/CD Setting up Declarative Pipelines using Groovy
Dashboard->New Item->my_first_build_pipeline->Pipeline->Ok->Pipeline->Definition-> Pipeline Script<br/>
Declarative Pipeline is a relatively recent addition to Jenkins Pipeline which presents a more simplified and opinionated syntax on top of the Pipeline sub-systems.<br/>

### 9.1. Jenkinsfile Script template
```jenkins
pipeline {
    agent { 
        node {
            label 'jenkins-agent-goes-here'
            }
      }
    stages {
        stage('Build') {
            steps {
                echo "Building.."
                sh '''
                echo "doing build stuff.."
                '''
            }
        }
        stage('Test') {
            steps {
                echo "Testing.."
                sh '''
                echo "doing test stuff..."
                '''
            }
        }
        stage('Deliver') {
            steps {
                echo "Deliver...."
                sh '''
                echo "doing delivery stuff.."
                '''
            }
        }
    }
}
```
Save -> Build Now

### 9.2. Jenkinsfile for Pipelines 
Create Jenkinsfile in Visual Studio Code 
```jenkins
pipeline {
    agent { 
        node {
            label 'docker-agent-python'
            }
      }
    triggers {
        pollSCM '*/5 * * * *'
    }
    stages {
        stage('Build') {
            steps {
                echo "Building.."
                sh '''
                cd myapp
                pip install -r requirements.txt
                '''
            }
        }
        stage('Test') {
            steps {
                echo "Testing.."
                sh '''
                cd myapp
                python3 hello.py
                python3 hello.py --name=Illya
                '''
            }
        }
        stage('Deliver') {
            steps {
                echo 'Deliver....'
                sh '''
                echo "doing delivery stuff.."
                '''
            }
        }
    }
}
```

## 10. Jenkinsfile from git repository
Dashboard->my_first_build_pipeline->Configure->Pipeline-Pipeline script  from SCM->SCM->Git->Repository->Repository URL->https://github.com/ILLYAKO/jenkins-journey.git->Script Path->Jenkinsfile-> Save

***

***


# Jenkins
https://www.youtube.com/watch?v=pMO26j2OUME&list=PLy7NrYWoggjw_LIiDK1LXdNN82uYuuuiC<br/>
_jenkins-docker-app_
1. Jenkins Container Setup
2. Create Multibranch Pipeline with Git Repo
3. Types of Credentials
4. Jenkinsfile<br/>
Code -> Commit-> Git Repo-> Trigger build -> Jenkinsfile:test, build, deploy

# 1. Jenkins Container Setup
>Run Jenkins in Docker Container

## 1.1. Find a Jenkins image in [dockerhub](https://hub.docker.com/)
The image '[jenkins/jenkins](https://hub.docker.com/r/jenkins/jenkins)' should be used.

## 1.2. Docker run option
* Expose port 8080 -- By default runs on that port
* Expose port 50000 -- Master/Slaver Communication
* Run in detached mode -- run container in the background
* Bind named volume -- persist data of Jenkins, bind host directory and container directory
* image version -- latest (jenkins/jenkins:lts)<br/>.

## 1.3. Run docker container in CLI
`docker run --name jenkins -p 8080:8080 -p 50000:50000 -d -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts`

### 1.3.1. Docker Container list
`docker ps`

### 1.3.2. Docker logs
`docker logs your_ContainerID`

#### 1.3.2.1  An **admin** user has been created and a password generated
```log
Jenkins initial setup is required. An admin user has been created and a password generated.
Please use the following password to proceed to installation:

3adc1a26a8fd4128a816ca8ba01da498

This may also be found at: /var/jenkins_home/secrets/initialAdminPassword
```
### 1.3.3. Open browser localhost:8080 and insert the admin password from the log

### 1.3.4. Install suggested plugins

### 1.3.5. Create the First Admin User
IlLya 1234 Illya K my@email.com Jenkins URL http://localhost:8080/ Save and Finish

### 1.3.6. + New Item
* Freestyle: simple, single tasks e.g. run tests
* Pipeline: whole delivery cycle e.g. test|build|... for a single branch
* Multibranch Pipeline : like pipeline for multiple branches

### 1.3.7. Go to Dashboard -> Manage Jenkins -> Manage Plugins
Updates<br/>
Available plugins<br/>
Installed plugins<br/>
Advanced settings<br/>
Download progress<br/>

# 2. Create Multibrach Pipeline with Git
## 2.1 + New Item
Name: "my-pipeline"
## 2.2. Multibranch Pipeline
Branch Source = Project you want to build<br/>
Add Source -> Git<br/>
Project Repository - Specify the URL of this remote repository. This uses the same syntax as your git clone command HTTPS.<br/>
https://github.com/ILLYAKO/jenkins-docker-app.git<br/>
Credentials - > choose created credentials for git repo.<br/>
Behaviours -> Add -> 
Behaviors: Discover branches<br/>
Filter by name (with regular expression) -> .* (default means all branches)<br/>

Build Configuration
Mode ->  by Jenkins(default)<br/>
Script Path -> Jenkinsfile(default)<br/>
Save

### 2.2.1 Jenkins Credentials
"Credentials" Plugin to store and manage them centrally<br/>
Dashboards -> Manage Jenkins -> Manage Credentials -> Credentials -> Jenkins System(Store) -> global(Domains)  -> Add Credentials

Kinds:<br/>
-Username with password<br/>
-GitHub App<br/>
-SSH Username with private key <br/>
-Secret file<br/>
-Secret text<br/>
-Certificate<br/>

Credential Scopes:<br/>
-System: Only available on Jenkins server NOT for Jenkins jobs<br/>
-Global: Everywhere accessible<br/>
-Project: Limited to project, ONLY with multibranch pipeline (on project page)<br/>
ID = Reference for your credentials 

#### 2.2.1.1 Create Jenkins Global Credentials
Kind: User with password<br/>
Scope: Global (Jenkins, nodes, items, all child items, etc)<br/>
Username: global<br/>
Password: 1234<br/>
ID: global<br/>

#### 2.2.1.1 Create Jenkins System Credentials
Kind: User with password<br/>
Scope: System (Jenkins and nodes only)<br/>
Username: system<br/>
Password: 1234<br/>
ID: system<br/>

### 2.2.2. Go to the pipeline "my-pipeline" git credentials
kind: username with password<br/>
Username: my@email.com<br/>
password: *******<br/>
ID: demo-app-git-credentials<br/>

### 2.2.3. Discover branches by name
Go Dashboard -> my-pipeline -> Configuration -> Branch Sources -> Behaviours -> Add <br/>
Behaviors: Discover branches<br/>
Filter by name(with regular expression):^dev|master|feature.*$<br/>

# 3. Basic Jenkinsfile
### 3.1. Pipeline Syntax
* Scripted
-first syntax<br/>
-Groovy engine<br/>
-Advanced scripting capabilities, high flexibility<br/>
-difficult to start<br/>
* Declarative
-recent addition
-easier to get started, but not that powerful
-pre-defined structure
### 3.2. Required Fields of Jenkinsfile
-'pipeline' must be top-level
-'agent' -where to execute
-'stages' -where the 'work' happens
   -'stage' and 'steps'
-'step'  -where execute a command in the Jenkins server
```
pipeline {
    agent any
    stages {
        stage("build") {
            steps {
                echo 'building the application...'
            }
        }
        stage("test") {
            steps {
                echo 'testing the application...'
            }
        }
        stage("deploy") {
            steps {
                echo 'deploying the application...'
            }
        }
    }
}
```
### 3.2.1. Scan Multibranch Pipeline Now
 Dashboard -> my-pipeline -> Scan Multibranch Pipeline Now
### 3.2.2. Scan Multibranch Pipeline Log
 Dashboard -> my-pipeline -> Scan Multibranch Pipeline Log

**Project configuration must be done in the project pipeline  or Jenkinsfile (NOT in the branch)**

### 3.2.3. Adjust and play Jenkinsfile directly in the version with Replay
Dashboard->my-pieline->branch->Build History(choose last)-> Replay -> Main Script-> Change -> Run

### 3.2.4. Add Groovy in the Jenkinsfile with the script
```Jenkinsfile
...
            steps {
                echo 'building the application...'
                script{
                    def test = 2+2 > 3 ? 'cool' : 'not good'
                    echo test
                }
            }
...

```

### 3.2.4. Restart from Stage
Dashboard->my-pieline->branch->Build History(choose dropdown menu) -> Restart from Stage -> Chose Stage -> Run

# 4. Trigger Jenkins build automatically
Git Integration<br/>
-Push Notification<br/>
-Polling for Changes<br/>
commit -> Git Repo -> trigger build<br/>

2 ways to trigger a build
-Push Notification: Version Control notifies Jenkins on a new commit(more efficient)<br/>
-Polling: Jenkins polls in regular intervals<br/>

### 4.1. Push notification
Trigger build:<br/>
-Install the Jenkins plugin based on your Version Control System<br/>
-Configure Repository Server Hostname<br/>
-Access Token and Credential in Dashboard->Manage Jenkins->Configure System->GitHub->Add GitHub Server<br/>
Developer->commits->Git Repo->pushes to->Jenkins Webhook url->Jenkins lets me trigger that build for you

### 4.2. Polling
Dashboard->my-pipeline->Configuration->Scan Multibranch Pipeline Triggers->Interval(1 hour)->Save
Goof strategy to configure both as a backup plan

# 5. Jenkinsfile configuration
>Scripted pipeline. Pipeline as a code
-scripted pipeline
-is created in your repository

### 5.1. From Scripted to Declarative Pipeline Syntax
Pipeline Syntax<br/>
* Scripted
-first syntax<br/>
-Groovy engine<br/>
-Advanced scripting capabilities, high flexibility<br/>
-difficult to start<br/>
* Declarative
-recent addition
-easier to get started, but not that powerful
-pre-defined structure

### 5.2. Required Fields of Jenkinsfile
-'pipeline' must be top-level
-'agent' -where to execute
-'stages' -where the 'work' happens
   -'stage' and 'steps'
-'step'  -where execute a command in the Jenkins server
```
pipeline {
    agent any
    stages {
        stage("build") {
            steps {
                echo 'building the application...'
            }
        }
        stage("test") {
            steps {
                echo 'testing the application...'
            }
        }
        stage("deploy") {
            steps {
                echo 'deploying the application...'
            }
        }
    }
}
```

### 5.3. Post Build Actions in Jenkinsfile
>Execute some logic AFTER all stages executed
Conditions:<br/>
-always
-success
-failure
Build Status or Build Status Changes

```
pipeline {
    agent any
    stages {
...        
    }
    post {
        always{}
        success{}
        failure{}
    }
}
```

### 5.4. Define Conditionals / When expression
> The "When condition" directs if steps will be executed
```
...
        stage("build") {
            when {
                expression {
                    BRANCH_NAME == 'dev' && CODE_CHANGE == true
                }
            }
            steps {
                echo 'testing the application...'
            }
        }
        stage("test") {
            when {
                expression {
                    BRANCH_NAME == 'dev' || BRANCH_NAME == 'master'
                }
            }
            steps {
                echo 'testing the application...'
            }
        }
...
```

### 5.5. Environmental Variables
> Jenkins variable located here http://localhost:8080/env-vars.html/
Double quotes must use.
```
pipeline {
    agent any
    environment {
        NEW_VERSION = '1.3.0'
    }
    stages {
        stage("build") {
            steps {
                echo "building the application version ${NEW_VERSION}"
            }
...
```
#### 5.5.1. Using Credentials in Jenkinsfile
1. Define Credentials in Jenkins GUI (Global Domain)
2. "credentials("credentialId")" binds the credentials to your env variable
3. For that you need a "Credentials Binding" Plugin
```
pipeline {
    agent any
    environment {
        NEW_VERSION = '1.3.0'
        SERVER_CREDENTIAS = credentials('server-credentials') // credentialID from Jenkins server 
    }
....
```

#### 5.5.2. Credentials in line
```
...
stage("deploy") {
    steps {
        echo 'deploying the application...'
        withCredentials([
            usernamePassord(credentials: 'server-credentials', usernameVariable: USER, passwordVariable: PWD)
        ]){
            sh "some script ${USER} ${PWD}" 
        }
    }
}
...
```
#### 5.5.3. Credentials Plugins:
-Credentials
-Credentials Binding

#### 5.6. Tools attribute for building tools
Access build tools for your projects<br/>
Only 3 build tools are available: gradle, maven, jdk
the tool should be preinstalled in the Jenkins server Dashboard -> Manage Jankins -> Global Tool Configuration
```
pipeline {
    agent any
    tools{
        maven 'Maven'
    }
...
```
#### 5.7. Jenkins Parameters
Types of Parameter:<br/>
-string (name, defaultValue, description)
-choice (name, choices, description)
-booleanParam (name, defaultValue, description)
```
pipeline {
    agent any
    parameters {
        string(name: 'VERSION', defaultValue: '', description: 'version to deploy on prod')
        choice(name: 'VERSION', choices: ['1.1.0', '1.2.0', '1.3.0'])
        booleanParam(name: 'executeTests', defaultValue: true)
    }
...

            when {
                expression {
                    params.executeTests == true
                }
            }
...
```
#### 5.7.1. Build with Parameters
If there is an empty parameter or choice, go to "Build with Parameters"<br/>
Jenkins Dashboard  -> my-pipeline -> master-> Build with Parameters

#### 5.8. Groovy script
All environmental variables in Jenkinsfile are available in the groovy script
##### 5.8.1. Groovy file
```groovy
def buildApp() {
    echo 'building the application from grovy script'
}
def testApp() {
    echo 'testing the application from grovy script'
}
def deployApp() {
    echo 'deploying the application from grovy script'
}
return this
```
##### 5.8.2. Groovy script in Jenkinsfile
```jenkins
def gv
pipeline {
    agent any
    parameters {
        string(name: 'VERSION', defaultValue: '', description: 'version to deploy on prod')
        choice(name: 'VERSION1', choices: ['1.1.0', '1.2.0', '1.3.0'])
        booleanParam(name: 'executeTests', defaultValue: true)
    }
    environment {
        NEW_VERSION = '1.3.0'
        SERVER_CREDENTIAS = credentials('server-credentials') // credentialID from jendins server 
    }
    stages {
        stage("init") {
            steps {
                script {
                    gv = load "script.groovy"
                }
            }
        }
        stage("build") {
            when {
                expression {
                    BRANCH_NAME == 'dev' && CODE_CHANGE == true
                }
            }
            steps {
                echo "building the application version ${NEW_VERSION}"
                script {
                    gv.buildApp()
                }
            }
        }
```
### 5.9. Adjust and play Jenkinsfile directly in the version with Replay
Dashboard->my-pieline->branch->Build History(choose last)-> Replay -> Main Script-> Change -> Run

***