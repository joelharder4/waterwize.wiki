# Aquametric Development Tools and Environment Setup

Welcome to the Aquametric Development Tools and Environment Setup documentation. This guide outlines the tools and setup required for our full stack application development, which is containerized using Docker. Developers are expected to code by attaching to the Docker containers.

## Table of Contents
1. [General Tools](#general-tools)
2. [Windows Setup](#windows-setup)
3. [OS/X Setup](#osx-setup)
4. [Linux Setup](#linux-setup)
5. [Developing in a Dockerized Environment](#developing-in-a-dockerized-environment)

## General Tools
Regardless of your operating system, you'll need the following tools:
- **Docker**: Ensure Docker is installed and running on your machine.
- **Docker Compose**: For managing multi-container Docker applications.
- **Visual Studio Code**: Recommended IDE with Docker extension.
- **Git**: For version control.


## Windows Setup
### Prerequisites
1. **Install Docker Desktop**: Download and install from the [Docker website](https://www.docker.com/products/docker-desktop).
2. **Install Git**: Download and install from the [Git website](https://git-scm.com/).
.

### Additional Steps
- Ensure Docker Desktop is configured to use Linux containers.
- Enable WSL 2 (Windows Subsystem for Linux) and set it as the default backend for Docker.

## OS/X Setup
### Prerequisites
1. **Install Docker Desktop**: Download and install from the [Docker website](https://www.docker.com/products/docker-desktop).
2. **Install Git with Homebrew**. `brew install git`. (if you aren't using homebrew you should be)

## Linux Setup
### Prerequisites
1. **Install Docker or Docker Desktop**: Follow the instructions for your specific distribution on the Docker website.
    - Install Docker Compose: Follow the instructions on the Docker Compose website.
    - Install Git: Use your distribution's package manager (e.g., apt, yum, dnf):
`sudo apt install git`

## Developing in a Dockerized Environment

Developing within Docker containers ensures consistency across all development environments. Here's how to get started:

### Step-by-Step Guide

1. **Clone the Repository**

    ```sh
    git clone https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize.git
    cd project
    ```

2. **Start Docker Containers**

    Use Docker Compose to start the application containers:

    ```sh
    docker-compose up -d --build
    ```

3. **Attach to a Container**

    Identify the container you need to attach to:

    ```sh
    docker ps
    ```

    Attach to the container (replace `container_id` with the actual ID):

    ```sh
    docker exec -it container_id /bin/bash
    ```

4. **Developing Inside the Container**

    Once attached, you can use command-line tools and run development scripts inside the container. For instance, to start the development server:

    ```sh
    npm start
    ```

5. **Syncing Code Changes**

    Ensure your local code changes are reflected in the container. This can be achieved by mounting your local project directory to the container in the `docker-compose.yml` file:

    ```yaml
    volumes:
      - ./your-local-project-path:/app
    ```

6. **Using VS Code Remote Development**

    VS Code has a Docker extension that allows you to develop directly inside containers. Install the [Remote - Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers), and follow the prompts to attach to a running container.