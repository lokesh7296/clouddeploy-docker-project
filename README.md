# CloudDeploy Pro

## Project Overview
A simple web application deployed using Docker and Nginx.

## Technologies Used
- Kali Linux
- Docker
- Nginx
- HTML
- Git

## Deployment Steps
1. Build Docker image.
2. Run Docker container.
3. Access application on port 8080.

## Docker Commands

Build:
docker build -t clouddeploy-app .

Run:
docker run -d -p 8080:80 --name clouddeploy-container clouddeploy-app

Access:
http://localhost:8080

## Project Status
Successfully deployed.
