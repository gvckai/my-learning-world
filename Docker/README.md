## Legacy technology
- Frontend+Backend -> Servlets, JSP, JDBC, etc.
- roboshop -> frontend+backend -> we should develop in single programming language
- bare metal servers -> 30days
- booting time -> from the time we get the server to the application running inside it 
- 2010-> Angular JS
- Frontend and backend are divided and connected through API
- Monolithic services
- Virtulisation
- Baremetal + Hypervisor (Host OS) + VM (Guest OS+RAM+CPU+HD)
- day -> we can create
- roboshop-frontend
- roboshop-backend
- 2015/2016 containerisation
- catalogue cart user shipping payment ratings dispatch -> Modular VM
- each component can be developed in iff languages
- each component is loosely coupled with API

- for resource utilisation. we create containers inside VM. our application run inside container
- Bare Metal + VM + Containers (few resources are private, few resources are shared) 
- 1. **less booting time with in sec**
- 2. **dynamic resource utilisation**
- 3. **less size**
- 4. **more portability**
- 5. **immutable **
- 6. **scalable and reliable**
- 7. **less privacy --> but we can address this**
- build the image
- run the image
- image
- Container -> Running instance of 
- AMI -> OS + System packages + application run time +app code +app libraries + service files --> AMI
- Image = Bare main OS + Required packaes + app code + libraries + required files alpine -> 500Mb
- Embedded OS

## /dev/mapper/RootVG-varVol    xfs       2.0G  556M  1.4G  28% /var
```
sudo lsblk
```
`NAME                 MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
nvme0n1              259:0    0   50G  0 disk
├─nvme0n1p1          259:1    0    1M  0 part
├─nvme0n1p2          259:2    0  122M  0 part /boot/efi
├─nvme0n1p3          259:3    0  488M  0 part /boot
└─nvme0n1p4          259:4    0 19.4G  0 part
  ├─RootVG-rootVol   253:0    0    6G  0 lvm  /
  ├─RootVG-swapVol   253:1    0    2G  0 lvm  [SWAP]
  ├─RootVG-homeVol   253:2    0  5.4G  0 lvm  /home
  ├─RootVG-varVol    253:3    0    2G  0 lvm  /var
  ├─RootVG-varTmpVol 253:4    0    2G  0 lvm  /var/tmp
  └─RootVG-logVol    253:5    0    2G  0 lvm  /var/log
`
## to extend the drive size
 ```
 sudo growpart /dev/nvme0n1 4
 ```
 ```
 sudo lvextend -L +30G /dev/RootVG/varVol
 ```
 ```
 sudo xfs_growfs /var
 ```
 ## /dev/mapper/RootVG-varVol    xfs        32G  776M   32G   3% /var
## Install Docker
## docker installation 
```
sudo dnf -y install dnf-plugins-core
```
```
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
```
```
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
```
sudo systemctl enable --now docker
```
```
sudo usermod -aG docker ec2-user
```
```
exit and login again
```

```
id ec2-user
```
- **uid=1001(ec2-user) gid=1001(ec2-user) groups=1001(ec2-user),989(docker)**

# Working with Images
 
 - **`docker pull <image>:<tag>`** — **Download an image from a registry (such as docker pull nginx:latest)**
 
 - **`docker build -t <name>:<tag>`** . — **Build an image from a Dockerfile in the current directory.**

 - **`docker images`** — **List locally stored images.**

 - **`docker tag <source_image> <target_image>`** **— Create a new tag/name for an existing image.**

 - **`docker push <username>/<image>:<tag>`** **— Upload an image to Docker Hub or another registry after running docker login**

 - **`docker rmi <image_id_or_name>`** **— Remove an unused image (-f to force)**
 
 ## Running and Managing Containers
- **`docker run -d --name <name> -p <host_port>:<container_port> <image>`** — **Create and start a container in detached (background) mode with port mapping.`upGrad`**

- **`docker run -it --rm <image> sh`** — **Start an interactive shell inside a container and auto-remove it when you exit.   `Docker`**

- **`docker ps`** — **List currently running containers.  `Docker`**

- **`docker ps -a`** — **List all containers, including stopped/exited ones.**
- **docker start** **`<container>`** /** docker stop** **`<container>`** / **docker restart** **`<container>`** — **Control container lifecycle.**   

- **docker rm** **`<container>`** — **Delete a stopped container (-f to force-remove a running one).  Docker**

## Troubleshooting, Logs, and Shell Access
- **docker logs -f `<container>`** — **Stream container standard output and error logs in real time.**   
- **docker exec -it `<container>`** **/bin/bash (or sh) — Open a shell inside an already running container to inspect files or environment variables.**   

docker inspect <container_or_image> — View full JSON configuration, IP address, mounts, and network settings.   
Medium

docker stats — View live CPU, memory, network, and disk I/O usage across running containers.   
TecMint: Linux Howtos, Tutorials & Guides

docker cp <container>:/path/in/container ./local/path — Copy files between a container and the host machine.   
Medium

4. Volumes, Networks, and Compose
docker volume create <vol_name> & docker volume ls — Create and list persistent storage volumes.   
Medium

docker network create <net_name> & docker network ls — Create and list container networks.   
Coursera

docker compose up -d — Build and start multi-container services defined in compose.yaml / docker-compose.yml.   
Medium

docker compose down — Stop and remove containers and default networks created by Compose.   
Medium

5. Cleanup and System Health
docker system df — Check how much disk space images, containers, volumes, and build cache use.

docker container prune — Remove all stopped containers.   
Coursera

docker image prune — Remove unused/dangling images.   
TecMint: Linux Howtos, Tutorials & Guides

docker system prune — Remove unused containers, networks, and images (add --volumes only when you are sure no needed volume data is unused).   
Medium

Quick Reference Table
Goal	Command
Run web app in background on port 8080	docker run -d --name web -p 8080:80 nginx
See all containers	docker ps -a
Tail container logs	docker logs -f web
Enter running container shell	docker exec -it web sh
Free disk space from stopped/unused items	docker system prune
```
docker images
# it will show the images
```
```
docker pa 
#it will show the running container in the 
```
```
docker pull nginx:latest
```
```
docker create nginx
```
```
docker start 4facfcf7d1ec # container ID
# start the container
docker ps 
```
- If you want to remove the container 
```
docker rm -f container ID
```
If you want to remove images in docker 
```
docker rmi image id or image name
```
```
docker run  nginx - it will pull and create container and start
docker run nginx = pull + creat + start -> in foreground
```

## Remember
- **one container is a process inside linux server**
- **it should run in foreround but we need to take it into background**
- **we can not aceeass systemctl inside containers**

**we need to take background**
 - **docker run -d nginx**
 - **-d - detached mode**

`docker run -d -p 80:80 nginx`
`docker run -d -p 8080:80 nginx`
-p port mapping

### if you want to login into container 

`docker exec -it acb733b574d5 bash/sh`: container id **-it intaractive terminal**
### if you want to check logs 
- `docker logs acb733b574d5` 
### if you want to check running logs 
- `docker logs -f acb733b574d5`
### How much memory container takes 
 - `docker stats` 
### If you want to inspect 
- `docker inspect container id`
### if you wnat to create name for container 
 `docker run -d -p 8081:80 --name fronttend nginx`
### if you want to remove all containers 
- docker ps -a -q
- docker rm -f `docker ps -a -q` : remove all the containers
# Now we need to create our own  image
that is 
- Docker file 
 - Instructions to create custome docker images
## FROM instractons :
- FROM should be the first instraction in Dockerfile. It reffers base OS.
 - docker build -t from:v1 .
  - dot repragents current directory
we canot push into docker gub
docker push from:v1 we can not push by using this command
we can tag 
 docker tag from:v1 docker.io/gvckcna/from:v1
if you want to push docker hub
   - docker login -u gvckcna then enter
   - provide passord
docker push gvckcna/from:v1

## RUN instraction
it is used to install package, confugure image etc.
we can have multiple instractions in docker file
 - one image has multiple run instatctions 
  FROM almalinux:9
  RUN dnf install nginx -y

## CMD instraction
- it is used to create container from the images
 **CMD ["nginx", "-g", "daemon off;"]**
 docker run -d 

 |RUN|CMD|
 |---|---|
 |**Run instruction executes at the time of image building** | **CDM instruction executes at the time of strting container**|
 |**One Dockerfile can have multiple RUN instructions**| **Only One CMD instruction** If we have multiple CMD instructions last instruction overwrite|

 ## EXPOSE Instruction
 - It is useed to for documentation purpose to let the user know what ports this container isopening. it will not open the ports just for information purpose

## ENV Instruction
- It is used to provide environment of the container as key value pair
 - ENV key="value" \
       key-1="value-1" 
## COPY Instruction
 - It is used to copy the files from local to image.

## ADD Instruction
 - ADD instruction is also used to copy files from local to image. but it has 2 extra capabilities
  1. ADD instruction can fetch content from internet directly.
  2. It can untar the file  utomatically insile image 

## ENTRYPOINT Instruction
- It is alsoused to start the container
## CMD VS ENTRYPOINT

| CMD | ENTRYPOINT|
|---|---|
|CMD command can be overriden.| ENTRYPOINT can not be overriden. If we try to do it will go and append|
|CMD can be used as supplier of default arguments to ENTRYPOINT command| we can use CMD and ENTRYPOINT together better result|

```
docker ps -a --no-trunc
```
## USER Instructions
USER instruction is used to let container know with which user it should run the container

## WORKDIR
WORKDIR instruction is used to change the directory 
changing directory inside image will not work with CD instruction, we need to use WORKDIR
## ARG
ARG instruction is used to set the variables at build time, we can not access arg value in the container
ARG can be the first instruction to supply variable to FROM instruction only you can not access after FROM instruction

```
docker build --build-arg course=devsecops -t arg:v1 .
docker build --build-arg version=10 -t arg:v1 .
```

## thir Class
 - **build** the image -> docker build
 - **run** the image -> docker run
 
 - **FROM** -> should be the first instruction in dockerfile, refers base OS
 - **RUN** -> used to install or configure image
 - **CMD** -> used to start the container
 - **ENTRYPOINT** -> used to start the container, but we cant override. combine with CMD
 - **LABEL** -> adds meta data
 - **EXPOSE** -> documentation about opened ports by container
 - **ENV** -> key value pairs for container
 - **COPY** -> copy the files from local to image
 - **ADD** -> same as copy but 2 extra capabilities. can download file from internet and
   untar the file directly
 - **ARG** -> used to send the args at build time, can be first instruction to supply 
   version to base image
 - **WORKDIR** -> set the directory in image and container
 - **USER** -> set the user before running container
 - **ONBUILD** -> creates conditions if someone uses our image

 - `docker build -t url/image-name:version`
 - `docker push url/image-name:version`

 ## docker networks
  1. **bridge -> default network type in docker. when we install docker creates virtual network interface by default, containers get IP from this. this is default. containers can communicate only through IP address but no through names. each time container restart we get diff IP. So docker recommends to create user defined bridge network where container name is used as DNS.**

  2. **host -> docker uses host network directly. there is no seperate network for docker. containers directly uses host pors and network**

  3. **overlay**

## docker compose

- **it is useful to define several containers inside YAML file. instead of multiple commands for building, running,  creation of networks, volumes, etc..**

- **declaravtive way of defining the container as services, we can mention dependency also here.. we can build all images at a time, run the containers and stop the containers, restart containers, etc.**

- **VM** -> multiple python apps. venv creates isolated folder to manage dependencies for each python application

- docker containers are ephemeral, if we remove container we loose data.

- usually conatainers are useful for stateless applications. we need to create volumes if we want to containerise stateful applications.
 - **un named volumes**
 - **named volumes**

- **un-named volumes:** we need to create directory and manage ourself

- **named volumes:** docker creates the directory and manages