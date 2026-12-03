# Docker Python Demo

A simple Python project demonstrating Git, GitHub,
Docker image building and container execution.

## Requirements

- Docker
- Git
- WSL 2 (for Windows users)

## Build the Docker Image

```bash
docker build -t docker-python-demo:1.0 .
```

## Run the Container

```bash
docker run --rm docker-python-demo:1.0
```

## Expected Output

The program displays a greeting, the Python version
and the operating system.