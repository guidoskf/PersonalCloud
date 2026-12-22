# Local Production Environment

## 1. Overview

PersonalCloud uses a local virtual machine to simulate a cloud production environment.

GitHub is the source of truth. The VM retrieves the project and runs its services independently of the development environment.

## 2. Infrastructure

- **Hypervisor:** Microsoft Hyper-V.
- **VM:** `PersonalCloud-Production`.
- **Generation:** 2.
- **Operating system:** Ubuntu Server 26.04.1 LTS (AMD64).
- **Resources:** 1 vCPU, 2 GB RAM, 40 GB dynamically expanding disk.
- **Network:** Hyper-V Default Switch.

## 3. Software

- Docker Engine.
- Docker Compose.
- Git.
- OpenSSH Server.

Docker installation and container execution were successfully validated.

## 4. Project Deployment

- **GitHub repository:** `https://github.com/guidoskf/PersonalCloud`
- **Production directory:** `/opt/PersonalCloud`
- **Branch:** `main`

The repository was cloned from GitHub and Homepage was successfully deployed using Docker Compose.

**Homepage image:** `ghcr.io/gethomepage/homepage:v2.8.0`

The container runs with a healthy status and listens on `127.0.0.1:3000` inside the VM.

## 5. Access and Administration

The VM is administered remotely from Windows using SSH.

Homepage is accessed through an SSH local port forward:

```powershell
ssh -L 3000:127.0.0.1:3000 pcadmin@<VM_IP>
```

The project is updated manually by pulling changes from GitHub and applying them with Docker Compose.

## 6. Pending Work

- Komodo integration.
- GitHub Actions CI.
- Automated deployment (CD).
- Monitoring and notifications.
- Reverse proxy and HTTPS.
- Backup and disaster recovery integration.
- Migration to a cloud VPS.

## 7. Related Documentation

- `docs/operations/homepage.md`
- `docs/runbooks/homepage-lifecycle.md`
- `docs/backup/backup-and-restore.md`
- `ARCHITECTURE.md`
- `PROJECT_STATE.md`
- `ROADMAP.md`