Link: https://learn.microsoft.com/en-us/training/modules/intro-to-containers/

In the corporate scenario we described earlier, you want to investigate the feasibility of packaging and running an app with Docker. You decide to build and deploy a Docker image running a test web app.

Docker uses the host computer's operating-system kernel to power the container

> Docker doesn't provide the level of isolation available with virtual machines. A virtual machine implements isolation at the hardware level. Docker containers share underlying operating system resources and libraries. However, Docker ensures that one container can't access another's resources unless the containers are configured to do so.

# Docker registries and Docker Hub
Docker images are stored and made available in registries. A registry is a web service to which Docker can connect to upload and download container images.

The most well-known registry is Docker Hub, which is a public registry. Many individuals and organizations publish images to Docker Hub, and you can download and run these images using Docker running on your desktop, on a server, or in the cloud

Often you'll find there's an image in Docker Hub that closely matches the type of app you want to containerize. You can download such an image and extend it with your application code.

Docker Hub contains many thousands of images.

*docker pull* command with the image name to retrieve an image

1. docker pull mcr.microsoft.com/dotnet/samples:aspnetapp
When you fetch an image, Docker stores it locally and makes it available for running containers. You can view the images in your local registry with the docker image list command
2. docker image list
The output looks like the following example:

Console
REPOSITORY TAG IMAGE ID CREATED SIZE
mcr.microsoft.com/dotnet/samples   aspnetapp           6e2737d83726        6 days ago   

# Run a Docker container
docker run mcr.microsoft.com/dotnet/samples:aspnetapp

Use the docker run command to start a container. Specify the image to run with its name or ID. If you haven't docker pulled the image already, Docker will do it for you.

By default, Docker doesn't allow inbound network requests to reach your container. You need to tell Docker to assign a specific port number from your computer to a specific port number in the container by adding the -p option to docker run. This instruction enables network requests to the container on the specified port.

``docker run -p 8080:80 -d mcr.microsoft.com/dotnet/samples:aspnetapp``

*docker ps* You can view active containers 

You can *stop an active container* with the docker stop command, specifying the container ID.

Bash
docker stop elegant_ramanujan

You can *restart a stopped container* with the docker start command. The main process of the container is started anew.

*remove* docker rm elegant_ramanujan

You can't remove a container that's running, but you can force a container to be stopped and removed with the -f flag to the docker rm command
``docker container rm -f elegant_ramanujan``

