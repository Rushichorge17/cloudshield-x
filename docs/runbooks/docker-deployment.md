# CloudShield X — Docker Deployment Runbook

## 1. Overview

CloudShield X is an independent DevOps and Cloud Engineering project focused on infrastructure security, application reliability, deployment automation and cost optimization.

This phase implements a containerized three-tier e-commerce application using Docker and Docker Compose.

## 2. Objectives

- Automate multi-container application deployment.
- Reduce manual deployment errors.
- Implement container health checks.
- Configure health-based service dependencies.
- Preserve database data using persistent storage.
- Restrict unnecessary host port exposure.
- Understand application failures and recovery mechanisms.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Docker | Application containerization |
| Docker Compose | Multi-container deployment |
| React | Frontend application |
| Nginx | Static file serving and reverse proxy |
| Node.js | Backend application |
| MongoDB | Database |
| Linux | Development environment |
| Git and GitHub | Version control |

The reference application is ProShop v2. Its original source code and license should be attributed to its original author.

## 4. Application Architecture

The application consists of three services:
```mermaid
flowchart TD
    U[User Browser] -->|localhost:8080| F

    subgraph N[cloudshield-network]
        F[Frontend - React and Nginx]
        B[Backend - Node.js]
        M[MongoDB]

        F -->|API Requests - Port 5000| B
        B -->|Database Queries - Port 27017| M
    end

    M --> V[(cloudshield-mongo-data)]
```

### Frontend

- Container: cloudshield-frontend
- Image: cloudshield-frontend:v2
- Technology: React and Nginx
- Internal port: 80
- Published address: 127.0.0.1:8080
- Responsibility: Serve the user interface and forward API requests.

### Backend

- Container: cloudshield-backend
- Image: cloudshield-backend:v1
- Technology: Node.js
- Internal port: 5000
- Responsibility: Process API requests and communicate with MongoDB.
- No published host port.

### Database

- Container: cloudshield-mongodb
- Image: mongo:7.0
- Internal port: 27017
- Responsibility: Store application data.
- No published host port.

## 5. Docker Networking

All three services communicate through a custom external Docker bridge network named cloudshield-network.

Docker provides internal DNS resolution, allowing containers to communicate using container names.

The frontend communicates with the backend through Nginx, and the backend communicates with MongoDB through the internal Docker network.

Only the frontend is published to the host, reducing unnecessary port exposure.

## 6. Persistent Storage

MongoDB uses an external named Docker volume:

cloudshield-mongo-data

The volume is mounted at /data/db inside the MongoDB container.

This configuration allows database data to survive container removal and recreation, provided the volume is preserved.

Persistent storage is not a replacement for database backups.

## 7. Health Checks

| Service | Health check | Interval | Timeout | Retries |
|---|---|---|---|---|
| MongoDB | mongosh database ping | 10s | 5s | 3 |
| Backend | Node.js HTTP request to /api/products | 15s | 5s | 3 |
| Frontend | curl HTTP request to Nginx | 15s | 5s | 3 |

The backend health check uses the existing Node.js runtime instead of installing additional HTTP utilities.

The frontend health check verifies that Nginx responds successfully.

The backend API endpoint is a temporary health check and will later be replaced with dedicated health endpoints.

## 8. Service Dependencies

The application follows this startup sequence:

MongoDB → Backend → Frontend

The backend waits until MongoDB becomes healthy.

The frontend waits until the backend becomes healthy.

Docker Compose service dependencies control startup ordering but do not continuously enforce dependency health after startup.

## 9. Deployment Procedure

Prerequisites:

- Docker installed.
- Docker Compose installed.
- Frontend and backend images available.
- External Docker network available.
- External MongoDB volume available.
- Backend environment file configured securely.

Validate the configuration:

```bash
docker compose config --quiet
```

Deploy the application:

```bash
docker compose up -d
```

Verify service status:

```bash
docker compose ps
```

Access the application:

http://localhost:8080

View application logs:

```bash
docker compose logs --tail=50
```

Stop and remove the Compose containers:

```bash
docker compose down
```

The external network and volume are preserved.

## 10. Failure Simulation and Recovery

The following scenarios were included in the reliability testing phase:

| Scenario | Expected behavior |
|---|---|
| Backend manually stopped | API requests fail while the frontend and database can remain running |
| MongoDB unavailable | Database-dependent backend requests fail |
| Frontend stopped | User interface becomes unavailable while internal services can remain running |
| Unexpected process exit | Docker restart policy attempts automatic recovery |
| Unhealthy running container | Docker reports unhealthy status without automatically restarting it |
| Container recreation | Database data remains available through the external volume |

All three application containers were confirmed running and healthy after the initial Docker Compose deployment.

An unexpected process exit was also tested using a temporary Node.js recovery lab container.

Detailed recovery times, restart counts and individual test results should be recorded from actual terminal output before making quantitative reliability claims.

## 11. Troubleshooting Commands

```bash
docker compose ps -a
docker compose logs backend --tail=50
docker compose logs frontend --tail=50
docker compose logs mongodb --tail=50
docker inspect cloudshield-backend
docker network inspect cloudshield-network
docker volume inspect cloudshield-mongo-data
```

Check the backend restart count:

```bash
docker inspect --format '{{.RestartCount}}' cloudshield-backend
```

## 12. Security Measures

- Backend container configured to run as a non-root user.
- Environment variables supplied at runtime.
- Backend and MongoDB ports not published to the host.
- Frontend port bound to localhost.
- Multi-stage frontend Docker build.
- Minimal backend base image.
- Application secrets excluded from version control.

## 13. Current Limitations

- Single-host deployment without high availability.
- MongoDB authentication requires further hardening.
- Dedicated health endpoints are not yet implemented.
- Automated vulnerability scanning is not yet integrated.
- Centralized monitoring and alerting are not yet implemented.
- Automated security patch validation is pending.
- Production-grade secret management is pending.
- Database backup and restore procedures require further validation.

## 14. Future Improvements

- Kubernetes orchestration.
- CI/CD automation using GitHub Actions.
- Infrastructure as Code using Terraform.
- GitOps using Argo CD.
- Monitoring using Prometheus and Grafana.
- Vulnerability scanning using Trivy.
- Automated security and reliability validation.
- Infrastructure cost optimization.

## 15. Conclusion

The Docker deployment phase establishes the foundation for CloudShield X by implementing automated application deployment, container networking, persistent storage, health checks and basic recovery mechanisms.

The next phase will migrate the application to Kubernetes and introduce advanced orchestration capabilities.