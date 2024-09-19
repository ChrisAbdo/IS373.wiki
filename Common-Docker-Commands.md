# Common Docker Commands

## Table of Contents

1. [Introduction](#introduction)
2. [Basic Commands](#basic-commands)
3. [Container Management](#container-management)
4. [Image Management](#image-management)
5. [Networking Commands](#networking-commands)
6. [Docker Compose Commands](#docker-compose-commands)
7. [Conclusion](#conclusion)

## Introduction

Docker commands are essential for managing containers and images effectively. This guide provides a comprehensive list of common Docker commands that every developer should know, along with brief explanations.

## Basic Commands

<details>
<summary>Click to expand Basic Commands</summary>

These are foundational commands for interacting with Docker:


# Check Docker version
docker --version

# Display Docker help
docker --help
</details>
Container Management
<details> <summary>Click to expand Container Management</summary>
Commands to manage Docker containers:



# List running containers
docker ps

# List all containers (including stopped ones)
docker ps -a

# Run a container
docker run <image_name>

# Stop a running container
docker stop <container_id>

# Start a stopped container
docker start <container_id>

# Restart a container
docker restart <container_id>

# Remove a container
docker rm <container_id>

# View container logs
docker logs <container_id>

# Execute a command inside a running container
docker exec -it <container_id> <command>
</details>
Image Management
<details> <summary>Click to expand Image Management</summary>
Commands for handling Docker images:



# List Docker images
docker images

# Pull an image from Docker Hub
docker pull <image_name>

# Build an image from a Dockerfile
docker build -t <image_name>:<tag> <path>

# Remove a Docker image
docker rmi <image_id>

# Tag an image
docker tag <image_id> <new_image_name>:<tag>

# Push an image to a Docker registry
docker push <image_name>:<tag>
</details>
Networking Commands
<details> <summary>Click to expand Networking Commands</summary>
Commands to manage Docker networking:


# List Docker networks
docker network ls

# Create a new network
docker network create <network_name>

# Connect a container to a network
docker network connect <network_name> <container_id>

# Disconnect a container from a network
docker network disconnect <network_name> <container_id>
</details>
Docker Compose Commands
<details> <summary>Click to expand Docker Compose Commands</summary>
Common commands for managing multi-container applications with Docker Compose:



# Start services defined in docker-compose.yml
docker-compose up

# Start services in detached mode
docker-compose up -d

# Stop services
docker-compose down

# View logs for services
docker-compose logs

# Scale services (e.g., run 3 instances of a service)
docker-compose up --scale <service_name>=<number>
</details>
Conclusion
Mastering these common Docker commands will significantly enhance your ability to manage containers and images efficiently. Whether you are deploying applications, managing environments, or collaborating with teams, these commands form the foundation of your Docker workflow.

Feel free to explore more advanced commands and features as you become more comfortable with Docker!