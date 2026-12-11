CloudDeploy Pro

A practical DevOps project demonstrating containerization, deployment, monitoring, CI/CD automation, backup and security using Docker and related technologies.

Project Overview

CloudDeploy Pro is a locally deployed containerized web application using Nginx and Docker. It demonstrates an end-to-end DevOps workflow.

Technologies Used

- Kali Linux
- Docker
- Docker Compose
- Nginx
- Prometheus
- Grafana
- cAdvisor
- Git and GitHub
- GitHub Actions
- Docker Hub

Project Features

- Docker containerization
- Docker Compose deployment
- Non-root Nginx container
- Container health checks
- Automatic restart policies
- Persistent Docker volumes
- Custom Docker networking
- Nginx reverse proxy
- Prometheus metrics collection
- Grafana monitoring dashboards
- CPU usage alerts
- Email notifications
- Docker container resource monitoring
- Grafana backup and restore
- Automated CI/CD pipeline
- Docker Hub image publishing

Application Access

Service| Local URL
Main Web Application| http://localhost:8084
Reverse Proxy| http://localhost:8086
Prometheus| http://localhost:9090
Grafana| http://localhost:3001
cAdvisor| http://localhost:8087

Deployment

Build Docker Image

docker build -t clouddeploy-app .

Run Docker Container

docker run -d -p 8080:8080 --name clouddeploy-container clouddeploy-app

Run Docker Compose

docker compose up -d --build

Monitoring

Prometheus collects container metrics from cAdvisor.

Grafana provides dashboards for:

- CPU Usage
- Memory Usage
- Network Receive
- Network Transmit

High CPU usage alerts are configured with email notifications.

CI/CD Pipeline

GitHub Actions automates:

1. Code checkout
2. Docker image build
3. Docker container testing
4. Docker Hub authentication
5. Docker image publishing

Backup and Restore

Grafana persistent data is backed up using Docker volumes and restored into a temporary test volume.

Useful Docker Commands

docker ps
docker stats
docker logs clouddeploy-compose
docker compose up -d
docker compose down
docker volume ls

Project Status

Successfully deployed and tested locally.

GitHub Actions CI/CD pipeline is passing.

Project Purpose

This project demonstrates practical DevOps skills including containerization, monitoring, automation, security and backup management.

Author

CloudDeploy Pro Project

Brand: CloudDeploy Technologies


