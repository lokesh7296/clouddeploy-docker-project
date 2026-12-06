# CloudDeploy Pro

A containerized web application deployed using Docker and Nginx.

## Project Overview

CloudDeploy Pro demonstrates a practical DevOps deployment workflow using Docker, Docker Compose and GitHub Actions.

## Technologies Used

- Kali Linux
- Docker
- Docker Compose
- Nginx
- HTML
- Git and GitHub
- GitHub Actions

## Features

- Docker containerization
- Docker Compose deployment
- Container health checks
- Restart policies
- Memory limits
- Persistent Docker volumes
- Custom Docker networking
- CI/CD pipeline

## Deployment Steps

### Build Docker Image

    docker build -t clouddeploy-app .

### Run with Docker

    docker run -d -p 8080:80 --name clouddeploy-container clouddeploy-app

### Run with Docker Compose

    docker compose up -d --build

## Access Application

    http://localhost:8084

## Useful Docker Commands

Check containers:

    docker ps

View logs:

    docker logs clouddeploy-compose

Check resource usage:

    docker stats

Stop Compose:

    docker compose down

## Project Status

Successfully deployed and tested locally.

## Author

CloudDeploy Pro Project
