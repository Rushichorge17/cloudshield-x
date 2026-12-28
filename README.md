# CloudShield X

## Project Overview

CloudShield X is a security-first, cloud-native infrastructure management platform designed to help small and medium-sized startups improve security, application reliability and infrastructure cost efficiency.

## Problem Statement

Startups often face security vulnerabilities, unexpected downtime, failed deployments and unnecessary infrastructure costs due to limited resources and dedicated engineering teams.

CloudShield X aims to address these challenges through automation, continuous monitoring and intelligent infrastructure decision-making.

## Key Features

- Automated vulnerability detection
- Safe security patch validation
- Secure CI/CD pipelines
- GitOps-based deployments
- Application monitoring and alerting
- Automated incident response
- Infrastructure cost optimization
- Performance validation
- Automated backup and recovery
- Custom infrastructure decision engine

## Architecture Principles

- Loosely coupled architecture
- Event-driven communication
- Zero Trust security
- Fault isolation
- Infrastructure as Code
- Security and reliability before cost optimization

## Planned Technology Stack

| Category | Technologies |
|---|---|
| Operating System | Linux |
| Version Control | Git, GitHub |
| Containerization | Docker |
| Orchestration | Kubernetes, Helm |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions |
| GitOps | Argo CD, Argo Rollouts |
| Security | Trivy, Gitleaks, Kyverno |
| Monitoring | Prometheus, Grafana |
| Alerting | Alertmanager |
| Cost Optimization | OpenCost |
| Performance Testing | k6 |
| Event Communication | NATS JetStream |
| Automation | Python, Bash |

## Project Constraints

- Zero-budget implementation
- Local-first development
- Open-source technologies
- Modular and scalable architecture

## Project Status

🚧 Under active development

Current Phase: Project Foundation

## Author

**Rushikesh Chorge**

Aspiring DevOps & Cloud Engineer

GitHub: [Rushichorge17](https://github.com/Rushichorge17)


## Day 2/60 — Docker Containerization & Networking

### Objectives

Containerize the three-tier application and establish secure communication between frontend, backend and database containers.

### Achievements

- Created a Dockerfile for the Node.js backend.
- Configured the backend to run as a non-root user.
- Implemented a multi-stage Docker build for the React frontend.
- Configured Nginx as a reverse proxy.
- Created a custom Docker bridge network.
- Configured persistent MongoDB storage.
- Implemented runtime environment variable configuration.
- Established internal container communication using Docker DNS.
- Deployed frontend, backend and MongoDB containers.
- Practised debugging and troubleshooting independently.

### Docker Images

| Component | Docker Image |
|---|---|
| Frontend | cloudshield-frontend:v2 |
| Backend | cloudshield-backend:v1 |
| Database | mongo:7.0 |

### Infrastructure Resources

| Resource | Name |
|---|---|
| Docker Network | cloudshield-network |
| Docker Volume | cloudshield-mongo-data |
| Frontend Container | cloudshield-frontend |
| Backend Container | cloudshield-backend |
| Database Container | cloudshield-mongodb |

### Security Measures

- Non-root backend container.
- Runtime environment variables.
- Localhost-bound published ports.
- Sensitive environment files excluded from Docker builds.
- Multi-stage frontend image build.

### Key Learnings

- Dockerfile instructions and image layers.
- Multi-stage Docker builds.
- Container networking and Docker DNS.
- Nginx reverse proxy configuration.
- Persistent volumes.
- Environment variable management.
- Container debugging and troubleshooting.

### Next Milestone

Automate multi-container deployment using Docker Compose and implement health checks, service dependencies and reliability testing.

## Day 3/60 — Docker Compose & Reliability Testing

### Achievements

- Automated three-tier application deployment using Docker Compose.
- Implemented health checks for frontend, backend and MongoDB.
- Configured health-based service dependencies.
- Implemented persistent MongoDB storage.
- Restricted unnecessary host port exposure.
- Configured automatic container restart policies.
- Migrated manually deployed containers to Docker Compose.
- Practised failure simulation and recovery testing.

### Deployment Status

| Service | Technology | Initial deployment status |
|---|---|---|
| Frontend | React + Nginx | Healthy |
| Backend | Node.js | Healthy |
| Database | MongoDB | Healthy |

### Deployment Commands

Validate the configuration:

```bash
docker compose config --quiet
```

Deploy the application:

```bash
docker compose up -d
```

Verify container status:

```bash
docker compose ps
```

Access the application at http://localhost:8080.

Prerequisites: Docker images, external network, external volume and backend environment configuration.

### Key Learnings

- Docker Compose deployment automation.
- Container health checks and restart policies.
- Service dependencies and internal networking.
- HTTP status codes and process exit codes.
- Application failure simulation and recovery.
- Persistent storage and container lifecycle management.

### Documentation

[Docker Deployment Runbook](docs/runbooks/docker-deployment.md)

### Next Milestone

Kubernetes deployment and orchestration.

## Day 4 — Kubernetes Orchestration and Reliability

### Completed Implementation

- Kubernetes deployment of a three-tier MERN application.
- Namespace-based resource organization.
- Frontend and backend Deployments.
- MongoDB StatefulSet with persistent storage.
- Internal service discovery and networking.
- ConfigMap and Secret-based configuration.
- Liveness and readiness probes.
- CPU and memory requests and limits.
- Resource monitoring using Metrics Server.
- Controlled failure and recovery experiments.
- Database persistence verification.

### Observed Results

| Metric | Result |
|---|---|
| Backend Pod recovery | 11 seconds |
| Frontend Pod recovery | 12 seconds |
| Average observed Pod recovery | 11.5 seconds |
| Database document counts preserved | 11/11 |
| Application recovery checks | 17/17 |
| Observed CPU usage | 144m |
| Observed memory usage | 290Mi |

These results represent controlled local experiments, not production benchmarks.

### Documentation

- [Kubernetes Architecture](docs/architecture/kubernetes-architecture.md)
- [Deployment Runbook](docs/runbooks/kubernetes-deployment.md)
- [Troubleshooting Runbook](docs/runbooks/kubernetes-troubleshooting.md)
- [Recovery Analysis](reports/kubernetes-recovery-analysis.md)
- [Resource Analysis](reports/kubernetes-resource-analysis.md)

### Next Phase

Implement automated CI/CD pipelines using GitHub Actions, followed by infrastructure automation, GitOps, security scanning and continuous monitoring.