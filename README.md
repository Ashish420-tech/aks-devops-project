# 🚀 End-to-End DevOps Project: AKS CI/CD Pipeline

## 📌 Overview
This project demonstrates a complete DevOps lifecycle using modern cloud-native tools.  
The application is containerized, built via CI, pushed to Azure Container Registry, and deployed on Azure Kubernetes Service using Infrastructure as Code.

---

## 🛠️ Tools & Technologies
- **GitHub** – Source Code Management
- **Jenkins** – CI Pipeline
- **Docker** – Containerization
- **Azure Container Registry (ACR)** – Image Registry
- **Terraform** – Infrastructure as Code
- **Azure Kubernetes Service (AKS)** – Container Orchestration
- **kubectl** – Kubernetes Management

---

## 🏗️ Architecture
GitHub → Jenkins → Docker → Azure Container Registry
↓
Terraform → AKS → LoadBalancer

---

## ⚙️ CI/CD Flow
1. Developer pushes code to GitHub
2. Jenkins pipeline triggers automatically
3. Docker image is built and tested
4. Image is pushed securely to ACR
5. AKS infrastructure is provisioned using Terraform
6. Application is deployed to AKS
7. Service exposed via Azure LoadBalancer

---

## 🚦 Health Check
Application exposes a `/health` endpoint for readiness validation:
```json
{ "status": "healthy" }
🧠 Key Learnings

Jenkins Docker permissions & pipeline troubleshooting

Secure ACR integration with AKS (Managed Identity)

Terraform-based AKS provisioning

Kubernetes deployment & service exposure

Real-world DevOps debugging (ports, images, CI failures)
Cleanup

All Azure resources are destroyed using:

terraform destroy

👨‍💻 Author

Ashish Mondal
DevOps | Cloud | CI/CD | Kubernetes
