# DevOps foundation
Docker, Docker Compose

### Test (Unit test and Integration test)
RSpec, Capybara, Selenium
### Deploy
Terraform
### CI/CD Pipeline (build, test, deploy)
Jenkins

## Docker
### Docker Installation
> Docker is a platform for running applications and their dependencies in isolated environments called containers, on nearly any operating system.
Homebrew (brew.sh)for installing applications on Mac(Linux)
Aptitude, YUM, and YaST are package managers that lets you install anything on the Mac

1.1. Install Homebrew
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

1.2.1 Install Docker on Linux
$ brew install cask docker //cask(third-part repository) installs Docker, Docker CLI, Docker Compose

1.2.2 [Install Docker on Windows](https://docs.docker.com/desktop/install/windows-install/)

1.3. Run Docker Desktop (Windows)

1.4. Test Docker
$ docker run hello-world

### [Dockerfile](https://docs.docker.com/)
>The Dockerfile is a manifest that describes the image that the container will use when we run it.
>Docker will do a few things. 
1. The Docker reads and parses the Dockerfile. 
2. The Docker fetches the parent image that this image is going to use. If there is no parent image that you're going to use, you would start from scratch. 
3. The Docker runs any commands, within the Dockerfile that is on top of that image and lastly if defined you can set a process that runs whenever a container from that image is spun up.

All of the configuration dependencies and environment dependencies and everything that the application needs will be expressed within the Dockerfile.

[Docker Hub](https://hub.docker.com/) is a repository of docker images.<br/>
'alpine' is the smallest version of the image

Dockerfiles lines:<br/>
`FROM nginx:alpine`  #_parent image:tag_<br/>

`MAINTAINER Illya Korotun <illya.korotun@gmail.com>`  #_author_<br/>
`COPY website /website`  #_copy context into the image host directory to the container directory_<br/>
`COPY nginx.conf /etc/nginx/nginx.cong`  #_copy config file to container_<br/>

`EXPLOSE 80` #we want to map one(80) of the ports on my Mac to the port on the container.

Build docker image<br/>
$ `docker build --tag website .`  # create image with tag/name "website" from "." (current directory)

Run Container<br/>
$ `docker run --publish 80:80 website`  # publish on ports HOST:Container

## Docker Compose manifest
>Docker compose is a simple and lightweight platform for running multiple container applications in a single stack and cretes a network.

**docker-compose.yml**<br/>
`version: '3.7'`  # docker compose version<br/>
`services:`<br/>
&nbsp;&nbsp;`website:` # service name usually equals the container name<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`build:` # looking for Dockerfile and build image<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`context: .` # Dockerfile address "."-current directory<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`ports:` # container ports HOST:Container<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- 80:80` # Dockerfile address "."-current directory<br/>

**Run** docker-comose and build container<br/>
`$ docker-compose run website`

**Up** docker-comose and build container and make port maping<br/>
`$ docker-compose up`

Show a list of the docker-compose container running in <br/>
`$ docker-compose ps`<br/>
Show a list of the docker container running<br/>
`$ docker ps`

Stop the running container and remove the network<br/>
`$ docker-compose down`<br/>

3. Testing App wtitth RSpec, Capybara and Selenium


