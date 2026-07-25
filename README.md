# Tadbir_Devops_Project
<div align="center">

# 🚀 Tadbir DevOps Project

### Production-Ready MERN Application deployed on AWS EKS using Kubernetes & DevOps Best Practices

![AWS](https://img.shields.io/badge/AWS-EKS-orange?style=for-the-badge&logo=amazonaws)
![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.34-blue?style=for-the-badge&logo=kubernetes)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker)
![Helm](https://img.shields.io/badge/Helm-Charts-0F1689?style=for-the-badge&logo=helm)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?style=for-the-badge&logo=prometheus)
![Grafana](https://img.shields.io/badge/Visualization-Grafana-F46800?style=for-the-badge&logo=grafana)

</div>

---

# 📖 Overview

Tadbir is a cloud-native MERN Stack application deployed on **Amazon EKS** following DevOps best practices.

The project demonstrates a complete Kubernetes production deployment including infrastructure provisioning, containerization, monitoring, ingress, and Helm packaging.

---

# 🏗️ Architecture

```
                    Internet
                        │
                        ▼
              AWS Application Load Balancer
                        │
                        ▼
                  Kubernetes Ingress
                        │
          ┌─────────────┴─────────────┐
          ▼                           ▼
     Frontend Service          Backend Service
          │                           │
          └─────────────┬─────────────┘
                        ▼
                  MongoDB StatefulSet
                        │
                       PVC
                        │
                      EBS Volume

```

---

# ☁️ AWS Services Used

- Amazon EKS
- Amazon EC2
- Amazon ECR
- Application Load Balancer (ALB)
- IAM
- IAM OIDC Provider
- VPC
- EBS CSI Driver
- CloudWatch (Optional)

---

# 🐳 Containerization

- Dockerized Frontend
- Dockerized Backend
- Dockerized Mongo Exporter
- Multi-stage Docker builds
- Images stored in Amazon ECR

---

# ☸️ Kubernetes Components

- Namespace
- Deployment
- StatefulSet
- Services
- ConfigMap
- Secret
- PersistentVolumeClaim
- Ingress
- Horizontal Scaling Ready

---

# 📦 Helm Chart

The application is packaged as a reusable Helm Chart.

```
helm/
│
├── Chart.yaml
├── values.yaml
├── templates/
│     ├── deployment.yaml
│     ├── service.yaml
│     ├── ingress.yaml
│     ├── statefulset.yaml
│     ├── pvc.yaml
│     └── ...
```

Deployment

```bash
helm install tadbir ./helm
```

Upgrade

```bash
helm upgrade tadbir ./helm
```

---

# 📊 Monitoring Stack

Monitoring is implemented using:

- Prometheus
- Grafana
- ServiceMonitor
- kube-prometheus-stack

Metrics collected from:

- Kubernetes Cluster
- Nodes
- Pods
- Node.js Application
- MongoDB
- Containers

---

# 📈 Grafana Dashboards

Included dashboards monitor:

- Kubernetes Cluster
- Node Metrics
- Pod Metrics
- Container Metrics
- Node.js Metrics
- MongoDB Metrics
- Resource Usage
- CPU
- Memory
- Network
- Disk

---

# 🔐 Security

- IAM Roles
- OIDC Provider
- Kubernetes Secrets
- Private ECR Images
- Least Privilege Access

---

# ⚙️ CI/CD Ready

The project is designed to support CI/CD pipelines using:

- GitHub Actions
- Amazon ECR
- Helm
- Kubernetes

Pipeline Flow

```
GitHub
   │
   ▼
GitHub Actions
   │
Build Docker Images
   │
Push to Amazon ECR
   │
Helm Upgrade
   │
Deploy to Amazon EKS
```

---

# 📂 Project Structure

```
Tadbir/
│
├── backend/
├── frontend/
├── helm/
├── monitoring/
├── k8s/
├── docker/
├── .github/workflows/
└── README.md
```

---

# 🛠️ Technologies

- Node.js
- React
- MongoDB
- Docker
- Kubernetes
- Helm
- AWS EKS
- Amazon ECR
- Prometheus
- Grafana
- GitHub Actions

---

# 🚀 Deployment

Clone Repository

```bash
git clone https://github.com/your-username/tadbir-devops.git
```

Build Images

```bash
docker build -t frontend .
docker build -t backend .
```

Push to ECR

```bash
docker push <your-ecr-repository>
```

Deploy

```bash
helm install tadbir ./helm
```

---

# 📸 Screenshots

## Application

> Add screenshots here

---

## Grafana Dashboard

> Add screenshots here

---

## Prometheus Targets

> Add screenshots here

---

## Kubernetes Resources

```bash
kubectl get all
```

---

# 🎯 Features

- ✅ Dockerized MERN Application
- ✅ Amazon EKS Deployment
- ✅ AWS ALB Ingress
- ✅ Helm Charts
- ✅ Prometheus Monitoring
- ✅ Grafana Dashboards
- ✅ Persistent Storage
- ✅ MongoDB StatefulSet
- ✅ Amazon ECR Integration
- ✅ IAM OIDC Authentication
- ✅ Production-ready Kubernetes Architecture

---

# 👨‍💻 Author

**Mohamed Ashraf**

DevOps Engineer | AWS | Kubernetes | Docker | Helm | Terraform

LinkedIn:
> https://www.linkedin.com/in/mohamed-qebal/

GitHub:
> https://github.com/Mohamed271162

---

# ⭐ If you like this project

Give it a ⭐ on GitHub!
