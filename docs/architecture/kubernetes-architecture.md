# CloudShield X — Kubernetes Architecture

## Overview

CloudShield X uses Kubernetes to manage a containerized three-tier application with automated recovery, service discovery, health checks, resource management and persistent storage.

## Architecture Diagram

```mermaid
flowchart TD
    U[User Browser] --> PF[Local Port Forward]
    PF --> FS[Frontend Service]
    FS --> FP[Nginx Frontend Pod]
    FP --> BS[Backend ClusterIP Service]
    BS --> BP[Node.js Backend Pod]
    CM[ConfigMap] --> BP
    SEC[Kubernetes Secret] --> BP
    BP --> MS[MongoDB Headless Service]
    MS --> MP[MongoDB StatefulSet Pod]
    MP --> PVC[PersistentVolumeClaim]
    PVC --> PV[PersistentVolume]
    FD[Frontend Deployment] --> FP
    BD[Backend Deployment] --> BP
    ST[StatefulSet Controller] --> MP
    MET[Metrics Server] -. Resource Metrics .-> FP
    MET -. Resource Metrics .-> BP
    MET -. Resource Metrics .-> MP
```

## Architecture Components

| Component | Technology | Purpose |
|---|---|---|
| Cluster | Minikube | Local Kubernetes environment |
| Namespace | cloudshield | Resource isolation |
| Frontend | Nginx Deployment | Website hosting and reverse proxy |
| Backend | Node.js Deployment | Application APIs |
| Database | MongoDB StatefulSet | Persistent application data |
| Networking | Kubernetes Services | Internal communication |
| Configuration | ConfigMap | Non-sensitive configuration |
| Credentials | Kubernetes Secret | Sensitive configuration |
| Storage | PVC and PV | Database persistence |
| Health management | Liveness and readiness probes | Container recovery and traffic management |
| Resource monitoring | Metrics Server | CPU and memory utilization |

## Current Limitations

The environment uses a single-node cluster and single-replica application workloads. It demonstrates local infrastructure reliability but does not provide production-grade high availability.