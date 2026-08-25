# Experiment 09 – Run a Container from Docker Hub

This experiment covers running the Ubuntu image, inspecting a running container, and running official Nginx and MongoDB images from Docker Hub.

## Ubuntu container

```bash
docker container run -it ubuntu top
```

## Nginx

```bash
docker container run --detach --publish 8080:80 --name nginx nginx
curl localhost:8080
```

## MongoDB

```bash
docker container run --detach --publish 8081:27017 --name mongo mongo:4.4
```

Screenshots, output transcripts, and HTML/browser output should be kept in this folder.
