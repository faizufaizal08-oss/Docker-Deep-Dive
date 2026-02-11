# 🐳 Docker Deep Dive :

# Introduction

Docker is a containerization platform that allows developers to package applications along with their dependencies into standardized units called **containers**.

These containers can run consistently across development, testing, and production environments.

---

# 📌 Table of Contents

1. What Problem Does Docker Solve?
2. Virtual Machines vs Docker
3. Docker Architecture (What Gets Installed?)
4. Dockerfile Deep Dive (Line-by-Line Explanation)
5. Key Docker Commands
6. Docker Networking
7. Volumes & Persistence
8. Docker Compose

---

# 1️⃣ What Problem Does Docker Solve?

Before Docker, software deployment often faced the issue:

> "It works on my machine but not on yours."

## ❌ Traditional Challenges

- Different OS environments
- Different runtime versions
- Missing dependencies
- Library conflicts
- Complex server setup
- Hard-to-reproduce bugs
- Deployment failures

Example:
- Development machine uses Node.js v18
- Production server uses Node.js v16
- Application crashes in production

---

## ✅ How Docker Solves This

Docker packages:
- Application source code
- Runtime (Node, Python, etc.)
- System libraries
- Dependencies
- Environment configuration

Into a **Docker Image** that runs inside a **Container**.

### Key Advantage

Build once → Run anywhere.

---

## 🎯 Benefits of Docker

- Environment consistency
- Lightweight and fast startup
- Efficient resource usage
- Easy scaling
- Simplified CI/CD
- Microservices architecture support

---

# 2️⃣ Virtual Machines vs Docker

## 🖥 Virtual Machines

Virtual Machines run on a hypervisor and include:

- Full Guest Operating System
- Application
- Dependencies
- Virtualized hardware

### Architecture

Hardware → Host OS → Hypervisor → Guest OS → App

### Limitations

- Large size (GBs)
- Slow boot time
- High resource usage
- OS duplication

---

## 🐳 Docker Containers

Containers share the host OS kernel and include only:

- Application
- Dependencies
- Runtime

### Architecture

Hardware → Host OS → Docker Engine → Containers

---

## Comparison Table

| Feature | Virtual Machine | Docker Container |
|----------|----------------|------------------|
| Size | GBs | MBs |
| Boot Time | Minutes | Seconds |
| OS Included | Yes | No |
| Performance | Slower | Near Native |
| Resource Usage | Heavy | Lightweight |

---

# 3️⃣ Docker Architecture (What Gets Installed?)

When Docker is installed, the following components are installed:

## 🔹 Docker Engine

The core component responsible for running containers.

### Components:

### 1. Docker Daemon (dockerd)
- Runs in the background
- Manages images, containers, networks, and volumes

### 2. Docker CLI
Command-line interface used to interact with Docker.

Examples:
```
docker build
docker run
docker ps
```

### 3. containerd
Low-level container runtime responsible for executing containers.

---

## Architecture Flow

User → Docker CLI → Docker Daemon → containerd → Containers

---

# 4️⃣ Dockerfile Deep Dive

Example Dockerfile:

```dockerfile
# Base Image
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy dependency files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy remaining application files
COPY . .

# Expose application port
EXPOSE 3000

# Default start command
CMD ["npm", "start"]
```

---

## Line-by-Line Explanation

### FROM
Specifies base image.
```
FROM node:18-alpine
```

---

### WORKDIR
Sets working directory inside container.
```
WORKDIR /app
```

---

### COPY
Copies files from host machine to container.
```
COPY package*.json ./
```

---

### RUN
Executes command during build process.
```
RUN npm install
```

Creates a new image layer.

---

### EXPOSE
Documents port used by container.
```
EXPOSE 3000
```

---

### CMD
Specifies default command when container starts.
```
CMD ["npm", "start"]
```

---

# 5️⃣ Key Docker Commands

## Image Management

```
docker build -t myapp .
docker images
docker rmi image_id
```

---

## Container Management

```
docker run -p 3000:3000 myapp
docker ps
docker ps -a
docker stop container_id
docker rm container_id
```

---

## Debugging

```
docker logs container_id
docker exec -it container_id sh
```

---

## Cleanup

```
docker system prune
docker image prune
docker container prune
```

---

# 6️⃣ Docker Networking

Docker provides built-in network drivers:

- bridge (default)
- host
- none

---

## Bridge Network

Default network driver.

Create custom network:
```
docker network create mynetwork
```

Run container on network:
```
docker run --network mynetwork --name backend myapp
```

Containers can communicate using container names.

---

## Port Mapping

```
docker run -p 8080:80 nginx
```

Format:
```
HOST_PORT:CONTAINER_PORT
```

---

## Inspect Networks

```
docker network ls
docker network inspect network_name
```

---

# 7️⃣ Volumes & Persistence

Containers are ephemeral by default.

If a container is removed, its data is lost.

---

## Named Volume

```
docker volume create mydata
docker run -v mydata:/app/data myapp
```

---

## Bind Mount

```
docker run -v $(pwd):/app myapp
```

---

## Volume vs Bind Mount

| Feature | Volume | Bind Mount |
|----------|--------|------------|
| Managed by Docker | Yes | No |
| Production Ready | Yes | Mostly Dev |
| Portable | Yes | OS Dependent |

---

## Why Use Volumes?

- Database storage
- File uploads
- Logs
- Persistent data

---

# 8️⃣ Docker Compose

Docker Compose is used to manage multi-container applications.

Example:

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - mongo

  mongo:
    image: mongo
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

---

## Docker Compose Commands

```
docker-compose up
docker-compose up -d
docker-compose down
docker-compose build
```

---

## Why Docker Compose?

- Manage multiple containers
- Automatic networking
- Shared volumes
- Simplified configuration
- Infrastructure as Code

---------------------------------------------------

# Best Practices

- Use lightweight base images (alpine)
- Use .dockerignore file
- Use multi-stage builds
- Avoid running containers as root
- Keep images small
- Use environment variables
- Remove unused images regularly

---

# Conclusion

Docker revolutionizes application deployment by providing:

- Environment consistency
- Lightweight containerization
- Faster deployments
- Simplified DevOps workflows
- Microservices support

It eliminates the "works on my machine" problem and ensures reliable software delivery across environments.

---
