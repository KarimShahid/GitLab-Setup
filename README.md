# GitLab CI/CD Pipeline on EKS — Project Summary

A self-hosted GitLab instance with a fully automated CI/CD pipeline that builds a Docker image and deploys it to an AWS EKS cluster, exposed publicly via an NGINX Ingress.

---

## What Was Built

### 1. Self-Hosted GitLab
A GitLab Community Edition instance was installed on a Ubuntu server and configured with a custom domain. This serves as the source control and CI/CD platform for the project.

### 2. GitLab Runner on EKS
A GitLab Runner was deployed inside an AWS EKS cluster using the official Helm chart. The runner uses Docker-in-Docker (DinD) to support building Docker images directly inside Kubernetes job pods. The runner namespace was configured with privileged pod security to support this.

### 3. CI/CD Pipeline
A two-stage pipeline was set up in `.gitlab-ci.yaml`:

- **Build stage** — On every commit, the pipeline builds a Docker image tagged with the commit SHA and pushes it to DockerHub.
- **Deploy stage** — The pipeline then authenticates with AWS, updates the kubeconfig for the EKS cluster, and rolls out the new image to the Kubernetes deployment. It waits for the rollout to complete before marking the job as successful.

### 4. Kubernetes Manifests
Kubernetes `Deployment` and `Service` manifests were applied to manage the application workload inside a dedicated `song-of-the-day` namespace.

### 5. Ingress
An NGINX Ingress resource was configured to route external traffic from the public domain `music.shahidkarim.com.np` to the application service running inside the cluster.

---

## End Result

The application is live and accessible at **http://music.shahidkarim.com.np**

Every push to the repository automatically triggers a full build and deploy cycle — from source code to a running container on EKS — with zero manual intervention.

---

## Tech Stack

| Component | Technology |
|---|---|
| Source Control & CI/CD | Self-hosted GitLab CE |
| Runner Deployment | Helm on AWS EKS |
| Container Build | Docker-in-Docker (DinD) |
| Image Registry | DockerHub |
| Cloud Platform | AWS (EKS) |
| Ingress Controller | NGINX |
| Container Orchestration | Kubernetes |
