# Azure AKS & Multi-Stage CI/CD Blueprint

A modular, reusable reference architecture demonstrating automated Azure infrastructure provisioning and zero-downtime Kubernetes deployments using **ARM Templates**, **Azure DevOps (ADO)**, and **AKS**.

## Architecture Highlights
- **Infrastructure as Code (IaC):** Parameterized Azure Bicep templates provisioning Azure Container Registry (ACR) and AKS with RBAC enabled.
- **Multi-Stage CI/CD:** Azure DevOps YAML pipeline automating Docker image build/push and controlled production deployment.
- **Security Best Practices:** Managed Identity integration (`SystemAssigned`) and disabled ACR admin user (`adminUserEnabled: false`).

## Repository Structure
``` text
├── infra/
│ └── azuredeploy.json # Reusable Azure AKS & ACR Bicep template
├── pipelines/
│ └── azure-pipelines.yml # Multi-stage CI/CD pipeline (Build & Deploy)
└── README.md

---
*Maintained by **S. StackSutra Tech** — Cloud Infrastructure & DevOps Consulting.*
