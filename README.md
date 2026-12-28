# Wisecow – DevOps Project

## Project Overview
Wisecow is a containerised application deployed on Kubernetes using an automated CI/CD pipeline.

## Technologies Used
- AWS EC2 – Cloud hosting
- Ubuntu – Operating system
- Docker – Containerisation
- Docker Hub – Image registry
- Kubernetes (K3s) – Container orchestration
- GitHub Actions – CI/CD automation
- GitHub Self-hosted Runner – Automated deployment
- TLS/HTTPS – Secure communication

## Architecture
1. Developer pushes code to GitHub.
2. GitHub Actions triggers the CI/CD workflow.
3. Docker image is built and pushed to Docker Hub.
4. Kubernetes pulls the updated image.
5. The Wisecow application is deployed on AWS EC2.
6. HTTPS is configured using a Kubernetes TLS secret and Ingress.

## Application Access
- HTTPS: https://13.233.106.74
- Docker Hub: https://hub.docker.com/r/savitha13052000/wisecow

**Note:** The HTTPS certificate is self-signed and may display a browser security warning.

## Kubernetes Deployment Commands

Check Kubernetes nodes:

```bash
sudo kubectl get nodes
```

Check application pods:

```bash
sudo kubectl get pods
```

Check services:

```bash
sudo kubectl get services
```

Check Ingress:

```bash
sudo kubectl get ingress
```

## CI/CD Pipeline
The GitHub Actions workflow automatically:
- Builds the Docker image.
- Pushes the image to Docker Hub.
- Updates the Kubernetes deployment.
- Verifies the rollout status.

## Repository
https://github.com/Savitha1305/wisecow

