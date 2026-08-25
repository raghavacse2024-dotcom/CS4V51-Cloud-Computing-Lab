# Experiment 08 – Creating and Executing Your First Container Using Docker

## Ubuntu

```bash
sudo apt update
sudo apt install -y docker.io
sudo docker run hello-world
```

## Build and run

```bash
docker build -t python-test .
docker run python-test
```

## Expected output

```text
Docker is magic!
```

The manual uses a `main.py` file plus a `Dockerfile` based on `python:latest`.
