# Docker Lab Submission

## Docker Installation Verification

```bash
docker --version
containerd --version
docker info
docker version
```

# Docker Lab Submission

## Docker Installation Verification

```bash
docker --version
containerd --version
docker info
docker version
```

## Search Docker Images

```bash
docker search ubuntu
```

## Pull Docker Images

```bash
docker pull ubuntu:20.04
docker pull nginx
docker pull httpd
```

## View Docker Images

```bash
docker images
```

## Run Nginx Container

```bash
docker run -it --name=mynginx nginx
```

## Run HTTPD Container

```bash
docker run -it -d --name=httpd-container httpd
```

## View Running Containers

```bash
docker ps
docker ps -a
docker ps -l
```

## Container Console Access

```bash
docker exec -it httpd-container /bin/bash
```

## Container Management

```bash
docker stop httpd-container
docker start httpd-container
docker restart httpd-container
docker kill httpd-container
```

## Remove Container

```bash
docker rm httpd-container
```

## Remove Docker Image

```bash
docker rmi ubuntu:20.04
```
