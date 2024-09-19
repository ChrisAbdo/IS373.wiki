Welcome to the IS373 wiki!

> [!IMPORTANT]
> This Wiki is a work in progress. It will be updated periodically as we learn more about the technology.

# Docker Notes

documentation about WSL2, all stuff required to run docker and all that. just writing this so i dont forget lol
containerization (docker, kubernetes), virtualization, kernels, commands, etc

laying a skeleton out for now. this is ai generated slop for now.

## 1. WSL2 (Windows Subsystem for Linux 2)

- Virtualization technology that enables running Linux environments on Windows
- Provides better performance and compatibility compared to WSL1
- Required for running Docker on Windows

## 2. Containerization

<a href="https://github.com/ChrisAbdo/IS373/wiki/Containerization">
  <img src="https://www.simform.com/wp-content/uploads/2022/05/containerization-use-cases.png" alt="Containerization Image">
</a>

Containerization is the process of packaging software code and all its dependencies into a single unit—called a container—that can run uniformly and consistently across any computing environment.

View the Wiki page here: [Containerization](https://github.com/ChrisAbdo/IS373/wiki/Containerization).

### Docker

- Open-source platform for developing, shipping, and running applications
- Uses containerization to package applications with their dependencies
- Key components:
  - Docker Engine
  - Docker Images
  - Docker Containers
  - Dockerfile
  - Docker Compose

### Kubernetes

- Open-source container orchestration platform
- Automates deployment, scaling, and management of containerized applications
- Key concepts:
  - Pods
  - Services
  - Deployments
  - Nodes
  - Clusters

## 3. Virtualization

![Alt text](https://www.cloud4u.com/upload/medialibrary/e69/what-is-a-virtualization-techology.png "Virtualization Diagram")

[link](https://github.com/ChrisAbdo/IS373/wiki/Virtualization)


- Technology that creates virtual versions of computing resources
- Types:
  - Full virtualization
  - Paravirtualization
  - Hardware-assisted virtualization

## 4. Kernels

- Core component of an operating system
- Manages system resources and hardware
- Provides low-level services to other parts of the OS

## 5. Common Docker Commands

<a href="https://github.com/ChrisAbdo/IS373/wiki/Containerization">
  <img src="https://user-images.githubusercontent.com/313480/210130087-62a755f7-499c-4f5a-a91c-9151ac82417e.png" alt="Docker Command Images">
</a>

- `docker run`: Create and start a container
- `docker build`: Build an image from a Dockerfile
- `docker pull`: Download an image from a registry
- `docker push`: Upload an image to a registry
- `docker ps`: List running containers
- `docker images`: List available images

## 6. Docker vs. Virtual Machines

- Containers share the host OS kernel, while VMs have their own OS
- Containers are lighter and faster to start compared to VMs
- VMs provide stronger isolation but consume more resources