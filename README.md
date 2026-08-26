# InkWell — AWS EKS DevSecOps

![InkWell blog platform home page](Scrn%20Shts/inkwell-home-ec2-deployment.png)

Production-style blog platform delivery on Amazon EKS: containerize a React + Node.js + PostgreSQL stack, publish images, deploy with GitOps, and expose traffic through NGINX Ingress — with GitHub Actions CI, layered security scanning, and Prometheus/Grafana observability.

---

## Overview

This project deploys InkWell, a 3-tier blog platform, using a cloud-native delivery path:

* GitHub as the source of truth
* GitHub Actions for lint, dependency audit, build, image scan, and image publish
* GHCR and Docker Hub as container registries
* Terraform for Amazon EKS Auto Mode infrastructure
* Kubernetes manifests for the full application stack
* Argo CD for GitOps on Amazon EKS
* NGINX Ingress for external traffic routing
* Prometheus and Grafana for cluster observability

A single repository carries the application, CI/CD workflow, Kubernetes manifests, and Terraform modules.

---

## Architecture

GitHub Repository
→ GitHub Actions (CI)
→ GHCR / Docker Hub
→ Kubernetes Manifest
→ Argo CD (GitOps)
→ Amazon EKS
→ inkwell-frontend → inkwell-backend → inkwell-db
→ NGINX Ingress
→ Users

Prometheus → Grafana (Metrics & Dashboards)

---

## CI/CD Pipeline

On every push and pull request:

1. Source is checked out and linted with ESLint (backend and frontend)
2. npm audit runs as a dependency vulnerability gate
3. Docker images are built and pushed to GHCR with SBOM and provenance
4. Trivy scans container images for CRITICAL and HIGH CVEs
5. Checkov validates Terraform and Kubernetes manifests
6. Hadolint checks Dockerfiles for best practices
7. On push to main, the K8s manifest image tags are updated in Git
8. Argo CD reconciles the cluster to the new tags

---

## Security Design

* CI credentials live in GitHub Secrets, not in source
* GHCR and Docker Hub tokens are injected at pipeline runtime
* AWS access follows IAM least privilege
* NetworkPolicies restrict DB access to backend only, and backend access to frontend only
* Container security contexts enforce non-root execution, read-only root filesystem, and dropped capabilities
* EBS volumes use gp3 with encryption at rest
* Application is not exposed through Pod IPs; traffic enters via Ingress and the load balancer

---

## Platform

### InkWell Application

3-tier blog platform — React frontend (Vite), Node.js Express backend, and PostgreSQL 16 database. Supports create, edit, delete posts and comments over REST API on ports 80 (frontend) and 5000 (backend).

### Docker

Multi-stage Docker images for backend and frontend so the stack runs the same on a laptop and on EKS. Published as `techonline077/inkwell-backend` and `techonline077/inkwell-frontend` on Docker Hub, and `ghcr.io/vazeer-shaik-aws/Inkwell/inkwell-*` on GHCR.

### GitHub Actions

DevSecOps quality gate: lint, dependency audit, build, image scan, IaC scan, and manifest update. Connects Git commits to versioned images and updated Kubernetes tags.

### Docker Hub / GHCR

Registries the cluster pulls from. Kubernetes never builds the app; it only runs the tagged images CI produced.

### Terraform

Provisions VPC, subnets, NAT gateway, and an EKS Auto Mode cluster (`inkwell-eks`, v1.32) in US East (N. Virginia) with envelope encryption and audit logging.

### Kubernetes

Single-file manifest (`k8s/inkwell.yaml`) templates Namespace, Secret, StorageClass, PVC, PostgreSQL, Backend, Frontend, Services, and NetworkPolicies. CI writes image tags so the next GitOps sync deploys the images that just shipped.

### Argo CD

GitOps control plane on EKS. Cluster state follows the Kubernetes manifest in Git.

### Amazon EKS

Managed Kubernetes in US East (N. Virginia). Hosts the InkWell workload, Services, and Ingress controller with Auto Mode node pools.

### NGINX Ingress

Routes external HTTP traffic to the frontend Service, which proxies `/api` requests to the backend.

### Prometheus and Grafana

Kubernetes metrics collected by Prometheus and visualized in Grafana dashboards for target health, container CPU, and memory usage.

---

## Tech Stack

Cloud: AWS (EKS Auto Mode, EC2, VPC, IAM, EBS, Load Balancer)
Containers: Docker, GHCR, Docker Hub, Kubernetes, NGINX Ingress
CI/CD: GitHub Actions, Argo CD
IaC: Terraform, Checkov
Security: Trivy, Hadolint, npm audit, NetworkPolicies
Observability: Prometheus, Grafana
Application: React 18, Node.js 20, Express, PostgreSQL 16

---

## Project Structure

* `frontend/` — React (Vite) SPA served by Nginx
* `backend/` — Node.js Express REST API
* `k8s/inkwell.yaml` — Namespace, Secret, PVC, DB, Backend, Frontend, NetworkPolicies
* `terraform/` — EKS Auto Mode cluster provisioning
* `.github/workflows/ci-cd.yml` — DevSecOps CI/CD pipeline
* `docker-compose.yml` — Local containerized development
* `deploy/` — EC2 bare-metal deployment scripts

---

## Key Highlights

* End-to-end path from Git push to running pods on EKS
* Automated lint, dependency audit, image build, and security scanning
* K8s manifest tag updates wired into GitOps
* Ingress and NGINX for external access
* NetworkPolicies for zero-trust pod communication
* Prometheus and Grafana observability stack
* Secrets kept out of source control

---

## Author

**Vazeer-Shaik**

GitHub: https://github.com/VazeerShaik-AWS

Portfolio: https://www.vazeershaik.in

---

## Focus

Building production-grade cloud-native delivery: CI, containers, GitOps, DevSecOps scanning, and secure Kubernetes exposure on AWS.
