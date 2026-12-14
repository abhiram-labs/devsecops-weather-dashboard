# DevSecOps CI/CD Pipeline for a Weather Dashboard

An end-to-end DevSecOps project demonstrating automated CI/CD, security scanning, containerization, and deployment of a FastAPI weather dashboard to AWS EC2.

## Project Overview

This project implements a secure CI/CD pipeline using GitHub Actions. It automates application testing, code security analysis, Docker image scanning, image publishing, deployment, and Dynamic Application Security Testing (DAST).

The application runs inside a Docker container on an AWS EC2 instance.

## Architecture

```text
Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions CI/CD Pipeline
   |
   +---- Continuous Integration
   |       +---- Ruff
   |       +---- Pytest
   |
   +---- Security Scanning
   |       +---- Gitleaks
   |       +---- Bandit
   |       +---- pip-audit
   |
   +---- SonarQube Cloud Analysis
   |
   v
Docker Image Build
   |
   v
Trivy Image Scan
   |
   v
Docker Hub
   |
   v
GitHub Actions CD Workflow
   |
   v
AWS EC2 Deployment
   |
   v
OWASP ZAP Baseline Scan
```
## Screenshots

### Weather Dashboard

![Weather Dashboard](docs/images/weather-dashboard.png)

### Successful CI/CD Pipeline

![CI/CD Pipeline](docs/images/cicd-pipeline.png)

## Technology Stack

| Category | Technologies |
|---|---|
| Application | Python, FastAPI |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Code Quality | Ruff, SonarQube Cloud |
| Security Scanning | Gitleaks, Bandit, pip-audit, Trivy |
| Container Registry | Docker Hub |
| Cloud Infrastructure | AWS EC2 |
| Deployment Runner | GitHub Self-hosted Runner |
| DAST | OWASP ZAP |
| Testing | Pytest |

## CI/CD Pipeline

### Continuous Integration

- Runs automatically on pull requests and pushes to the main branch.
- Performs Python linting and formatting checks using Ruff.
- Executes automated tests using Pytest.

### Security Scanning

- Gitleaks scans for accidentally committed secrets.
- Bandit checks Python code for common security issues.
- pip-audit checks Python dependencies for known vulnerabilities.
- Trivy scans the Docker image for HIGH and CRITICAL vulnerabilities.
- SonarQube Cloud performs code analysis and Quality Gate evaluation.

### Continuous Deployment

- Docker images are tagged using the Git commit SHA.
- Images are published to Docker Hub after the required checks succeed on the main branch.
- GitHub Actions triggers the deployment workflow after a successful CI/CD workflow.
- A self-hosted GitHub Actions runner on AWS EC2 performs deployment.
- Deployment uses the immutable commit SHA image tag.
- Application health is checked after deployment.
- Rollback is performed if deployment fails.

### Dynamic Application Security Testing

- OWASP ZAP Baseline Scan runs after deployment.
- The scan targets the deployed application locally on the EC2 instance.
- Scan reports are uploaded as GitHub Actions artifacts.

## Security Controls

- GitHub branch protection rules require pull requests and successful status checks.
- GitHub Actions secrets are used for sensitive credentials.
- Docker containers run as a non-root user.
- Docker images are scanned before publishing.
- Deployment uses commit SHA image tags.
- Deployment failures trigger rollback.
- Security findings are documented for review and remediation.

### Security Findings

The OWASP ZAP baseline scan completed successfully.

The initial scan reported:

| Risk Level | Findings |
|---|---:|
| High | 0 |
| Medium | 2 |
| Low | 5 |
| Informational | 2 |

The findings and initial ownership assessments are documented in:

`docs/security/zap-findings.md`

A time-limited Trivy exception is documented in `.trivyignore` for a HIGH-severity vulnerability. It is subject to review before its expiry date and is not considered a remediation.

## AWS Infrastructure

The application is deployed on an AWS EC2 Ubuntu instance.

The EC2 instance hosts:
- Docker Engine
- Docker Compose
- GitHub Actions self-hosted runner
- Weather Dashboard container

The EC2 security group restricts SSH and application access to the configured source IP.

## Local Setup

### Prerequisites

- Git
- Python
- Docker
- Docker Compose

### Clone the repository

```bash
git clone https://github.com/abhiram-labs/devsecops-weather-dashboard.git
cd devsecops-weather-dashboard
```

### Run using Docker Compose

```bash
docker compose up -d --build
```

Access the application:

```text
http://localhost:8000
```

### Stop the application

```bash
docker compose down
```

## Project Structure

```text
devsecops-weather-dashboard/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── devsecops.yml
│       └── cd.yml
│
├── docs/
│   ├── images/
│   │   ├── cicd-pipeline.png
│   │   └── weather-dashboard.png
│   │
│   └── security/
│       └── zap-findings.md
│
├── tests/
│   └── test_app.py
│
├── templates/
│   └── index.html
│
├── .dockerignore
├── .gitignore
├── .pre-commit-config.yaml
├── .trivyignore
├── app.py
├── docker-compose.yml
├── Dockerfile
├── pytest.ini
├── requirements.txt
├── sonar-project.properties
└── README.md
```

## Project Verification

The following have been successfully verified:

- Automated CI workflow execution.
- Security scanning and SonarQube Quality Gate.
- Docker image build and Trivy scanning.
- Docker Hub image publishing.
- Automated deployment to AWS EC2.
- Deployment rollback testing.
- OWASP ZAP baseline scan.
- Successful live application access and weather searches.

## Learning Outcomes

This project demonstrates practical experience with:

- Building CI/CD pipelines using GitHub Actions.
- Integrating security tools into CI/CD workflows.
- Containerizing applications with Docker.
- Publishing and deploying immutable Docker images.
- Deploying applications on AWS EC2.
- Configuring and managing self-hosted GitHub Actions runners.
- Implementing deployment health checks and rollback.
- Performing DAST using OWASP ZAP.
- Documenting and assessing security findings.