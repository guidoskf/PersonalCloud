# PersonalCloud — Project State

## 1. Project Overview

PersonalCloud is a self-hosted infrastructure project designed to implement and operate personal services while developing practical DevOps skills.

GitHub is the source of truth for project configuration and documentation.

## 2. Development Environment

- Windows 11 Pro.
- Ubuntu on WSL2.
- Visual Studio Code.
- Docker Desktop.
- Git.

## 3. Production Environment

A local production environment simulates a cloud-hosted Linux server.

- Hypervisor: Hyper-V.
- VM: PersonalCloud-Production.
- OS: Ubuntu Server 26.04.1 LTS (AMD64).
- Resources: 1 vCPU, 2 GB RAM, 40 GB virtual disk.
- Container runtime: Docker Engine.
- Orchestration: Docker Compose.

The VM retrieves the project from GitHub and runs services independently of the development environment.

## 4. Implemented Components

- GitHub repository established as source of truth.
- GitHub Actions CI workflow implemented.
- YAML syntax validation automated.
- Docker Compose configuration validation automated.
- Main branch protection configured to require Pull Requests and successful CI checks.
- Local production VM deployed.
- Homepage v2.8.0 successfully deployed and validated in production.

## 5. Planned Applications

- Homepage: administration dashboard.
- Komodo: Docker management and deployment.
- Beszel: host monitoring.
- Gatus or Uptime Kuma: availability monitoring (one solution to be selected).
- Caddy: reverse proxy and TLS.
- ntfy: notifications.

Homepage is currently the only application deployed in production.

## 6. Pending Work

- Install and configure Komodo.
- Implement automated deployment (CD).
- Integrate GitHub Actions with the deployment process.
- Deploy remaining applications.
- Configure monitoring, notifications and reverse proxy.
- Implement backup and disaster recovery procedures.
- Develop infrastructure automation using Terraform and Ansible.
- Evaluate cloud VPS deployment.

## 7. Future Infrastructure

Kubernetes, Helm, Argo CD and GitOps are planned for later stages.

The long-term disaster recovery strategy is Warm Standby with a secondary host and semi-automated failover.