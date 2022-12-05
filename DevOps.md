# DevOps foundation
Docker, Docker Compose

### Test (Unit test and Integration test)
RSpec, Capybara, Selenium
### Deploy
Terraform
### CI/CD Pipeline (build, test, deploy)
Jenkins

## 1. Docker
### Docker Installation
> Docker is a platform for running applications and their dependencies in isolated environments called containers, on nearly any operating system.
Homebrew (brew.sh)for installing applications on Mac(Linux)
Aptitude, YUM, and YaST are package managers that let you install anything on the Mac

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
3. The Docker runs any commands, within the Dockerfile that is on top of that image, lastly if defined you can set a process that runs whenever a container from that image is spun up.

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
$ `docker build --tag website .`  # create an image with tag/name "website" from "." (current directory)

Run Container<br/>
$ `docker run --publish 80:80 website`  # publish on ports HOST:Container

## 2. Docker Compose manifest
>Docker compose is a simple and lightweight platform for running multiple container applications in a single stack and creating a network.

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

## 3. Testing App with RSpec, Capybara, and Selenium
* RSpec is a Ruby-based testing framework. RSpec is looking for a folder called Spes and `_spec.rb` files (ex. page_spec.rb).
* Capybara is a tool that lets you use a web driver to create a browser and interact with the website. It gets the HTML of a website, run Javascript, and tests things like a button looking like it should look.
* The web driver, which is what spins up the browser and runs tests against it.
* Rack Test is a very simple web browser that just renders HTML and tests it, but it can't do more complicated things like running Javascript or computing CSS.
* Selenium is a web driver that spins up a real web browser and tests against whatever the web browser sees, which is nice because our website does have computed CSS, and spinning up a real web browser and getting the results of that computed CSS.

### 3.1 Create new directories 'spec' and 'spec/unit' in the project root directory<br/>
`$ mkdir spec`<br/>
`$ mkdir spec/unit`<br/>
#### 3.2 Create a new file page_spec.rb<br/>
`$ touch spec/unit/page_spec.rb`
```
# spec/unit/page_spec.rb
require 'capybara'
require 'capybara/dsl'

describe "Ecample page render unit tests" do
  it "Shold show the Explore California logo" do
  end
end
```

