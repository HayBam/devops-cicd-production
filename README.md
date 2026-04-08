# CI/CD Pipeline for Containerized Applications on Amazon EKS

An end-to-end GitOps workflow that takes a code change from a developer's laptop all the way to a running application inside an Amazon EKS cluster — with automated builds, security scanning, and continuous delivery.

## Overview

This project implements an automated CI/CD pipeline that builds, scans, and deploys containerized applications to Amazon Elastic Kubernetes Service (EKS). Every code push triggers a full pipeline run, ensuring fast, secure, and reproducible deployments.

## Architecture

The pipeline integrates the following tools and services:

| Stage | Tool | Purpose |
|---|---|---|
| Source control | **GitLab** | Hosts the application source code and Dockerfile |
| CI/CD orchestration | **GitLab CI/CD** | Triggers and runs the pipeline on every push |
| Platform validation | **Amazon EKS** | Target Kubernetes platform check |
| Dockerfile linting | **Hadolint / Dockerfile linter** | Validates Dockerfile syntax and best practices |
| Image build | **Docker** | Builds the container image |
| Image registry | **Amazon ECR** | Stores versioned container images |
| Security scanning | **Snyk** | Scans the container image for vulnerabilities |
| GitOps delivery | **ArgoCD** | Syncs the latest image to the EKS cluster |
| Runtime | **Amazon EKS** | Runs the deployed application |

## Workflow

1. **Code change pushed** — A developer pushes code changes to the GitLab repository.
2. **Pipeline triggered** — The push triggers the automated CI/CD pipeline.
3. **Platform check** — The pipeline validates the target Amazon EKS environment.
4. **Dockerfile syntax check** — The Dockerfile is linted for syntax and best-practice violations.
5. **CI build stage** — A new container image is built from the Dockerfile.
6. **Image pushed** — The built image is pushed to Amazon Elastic Container Registry (ECR).
7. **Image scanned** — Snyk scans the container image for known vulnerabilities.
8. **ArgoCD authentication** — The pipeline authenticates to ArgoCD to initiate deployment.
9. **Cluster sync** — ArgoCD syncs the latest image to the application running inside the EKS cluster.

## Prerequisites

Before setting up this pipeline, ensure you have:

- An **AWS account** with permissions to manage EKS and ECR
- A running **Amazon EKS cluster**
- An **Amazon ECR repository** for storing container images
- A **GitLab account** with a repository for your application
- **ArgoCD** installed and configured on your EKS cluster
- A **Snyk account** and API token
- **kubectl**, **aws-cli**, and **docker** installed locally for testing

## Repository Structure

```
.
├── .gitlab-ci.yml          # GitLab CI/CD pipeline definition
├── Dockerfile              # Container image definition
├── k8s/                    # Kubernetes manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── argocd/                 # ArgoCD application manifests
│   └── application.yaml
├── src/                    # Application source code
└── README.md
```

## Setup

### 1. Clone the repository

```bash
git clone https://gitlab.com/<your-org>/<your-repo>.git
cd <your-repo>
```

### 2. Configure GitLab CI/CD variables

In your GitLab project, navigate to **Settings → CI/CD → Variables** and add:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `ECR_REPOSITORY`
- `SNYK_TOKEN`
- `ARGOCD_SERVER`
- `ARGOCD_AUTH_TOKEN`

### 3. Configure ArgoCD

Apply the ArgoCD application manifest to your EKS cluster:

```bash
kubectl apply -f argocd/application.yaml
```

### 4. Push a change

Once everything is wired up, push a commit to trigger the pipeline:

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

## Pipeline Stages

The `.gitlab-ci.yml` defines the following stages:

- `validate` — Platform and Dockerfile checks
- `build` — Build the container image
- `push` — Push the image to Amazon ECR
- `scan` — Run Snyk vulnerability scan
- `deploy` — Trigger ArgoCD sync

## Security

- All container images are scanned with **Snyk** before deployment.
- Secrets are managed through GitLab CI/CD masked variables.
- ArgoCD uses GitOps principles to ensure the cluster state always matches the declared state in Git.

## Contributing

Contributions are welcome! Please open an issue or submit a merge request.

## License

This project is licensed under the MIT License — see the `LICENSE` file for details.
