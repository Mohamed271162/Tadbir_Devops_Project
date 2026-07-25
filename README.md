<<<<<<< HEAD
# Tadbir - AI-Powered Workforce Management System

> **Tadbir** is a comprehensive SaaS solution designed to streamline workforce management. It combines intelligent scheduling, automated time tracking, and AI-driven insights to boost productivity and reduce administrative overhead.

---

## Key Features

### AI Smart Scheduler (Powered by Gemini)
- **Voice & Text Commands:** Create complex schedules using natural language (e.g., *"Create morning shifts for Ahmed next week"*).
- **Auto-Correction:** Handles timezone differences and date parsing automatically.
- **Smart Preview:** Review and edit AI-suggested shifts before publishing.

### Advanced Shift Swapping
- **Conflict Detection:** Prevents employees from accepting swaps if they are already scheduled.
- **Direct & Open Swaps:** Employees can trade directly with a colleague or post an open request.
- **Shift-for-Shift:** Supports mutual exchange of shifts in a single transaction.
- **Approval Workflow:** Admins have full control to approve or reject swaps.

### Time Tracking & Attendance
- **Geolocation Check-in:** Secure clock-in/out with location tracking.
- **Live Status:** Real-time dashboard showing who is present, late, or on break.
- **Break Management:** Track break durations and calculate net working hours.
- **Smart Overtime:** Automated calculation of overtime based on shift types (Regular vs. Holiday).

### Analytics & Reports
- **AI Insights:** Generates qualitative summaries of performance and attendance trends using Gemini AI.
- **Export Options:** Download reports as PDF or Excel.
- **Detailed Metrics:** Track attendance rates, punctuality scores, and shift completion rates.

### Subscription & Payments
- **Multi-Tenancy:** Supports multiple companies with different subscription plans.
- **Payment Gateway:** Integrated with **Paymob** for secure transactions.
- **Plan Management:** Dynamic limits on branches and employees based on the plan.

---

## Tech Stack

### Frontend
- **Framework:** React 19 (Vite)
- **Styling:** Tailwind CSS v4
- **State Management:** React Context API
- **Visualization:** Recharts, FullCalendar
- **UI Components:** Lucide React, SweetAlert2, Framer Motion
- **Localization:** i18next (Arabic/English RTL/LTR support)

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB (Mongoose)
- **Authentication:** JWT, Google OAuth 2.0
- **AI Engine:** Google Gemini API
- **Email Service:** Nodemailer
- **Payments:** Paymob API


## Getting Started

Follow these steps to run the project locally.

### Prerequisites
- Node.js (v18+)
- MongoDB (Local or Atlas)
- Google Gemini API Key
- Paymob Account (for payments)

### 1. Clone the Repository
```bash
git clone 
cd shift-planner
```
## 2. Backend Setup
```bash
cd server
npm install
```
## Create a .env file in the server directory:
```bash
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret
GEMINI_API_KEY=your_google_gemini_key
PAYMOB_API_KEY=your_paymob_key
PAYMOB_INTEGRATION_ID=your_integration_id
PAYMOB_HMAC_SECRET=your_hmac_secret
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_app_password
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=http://localhost:5000/api/auth/google/callback
FRONTEND_URL=http://localhost:5173
```
## Run the server:
```bash
npm run dev
```
## 3. Frontend Setup:
```bash
cd client
npm install
```
## Create a .env file in the client directory:
```bash
VITE_API_URL=http://localhost:5000
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```
## Run the client:
```bash
npm run dev
npm run dev
```

## 4. Production Deployment

### Google OAuth Configuration
When deploying to production (e.g., Vercel), you MUST add your production callback URL to the **Authorized redirect URIs** in your [Google Cloud Console](https://console.cloud.google.com/apis/credentials).

- **URI Format:** `https://your-backend-domain.com/api/auth/google/callback`
- **Example:** `https://tadbir-six.vercel.app/api/auth/google/callback`

### Vercel Environment Variables
Ensure the following variables are set in your Vercel project settings:

**Backend Project:**
- `FRONTEND_URL`: `https://your-frontend-domain.app`
- `GOOGLE_REDIRECT_URI`: `https://your-backend-domain.app/api/auth/google/callback`

**Frontend Project:**
- `VITE_API_URL`: `https://your-backend-domain.app`
- `VITE_FRONTEND_URL`: `https://your-frontend-domain.app`
## Security Features
- RBAC: Role-Based Access Control (Platform Owner, Super Admin, Branch Admin, Employee).

- Data Isolation: Strict tenant isolation ensuring companies cannot access each other's data.

- Secure Auth: JWT with Refresh Tokens and HTTP-only cookies.

- Validation: Robust input validation using Mongoose and Zod logic.

## Contributing
- Contributions are welcome! Please fork the repository and create a pull request.

## License
- This project is licensed under the MIT License.
=======
# Tadbir_Devops_Project
<div align="center">

#  Tadbir DevOps Project

### Production-Ready MERN Application deployed on AWS EKS using Kubernetes & DevOps Best Practices

![AWS](https://img.shields.io/badge/AWS-EKS-orange?style=for-the-badge&logo=amazonaws)
![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.34-blue?style=for-the-badge&logo=kubernetes)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker)
![Helm](https://img.shields.io/badge/Helm-Charts-0F1689?style=for-the-badge&logo=helm)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?style=for-the-badge&logo=prometheus)
![Grafana](https://img.shields.io/badge/Visualization-Grafana-F46800?style=for-the-badge&logo=grafana)

</div>

---

#  Overview

Tadbir is a cloud-native MERN Stack application deployed on **Amazon EKS** following DevOps best practices.

The project demonstrates a complete Kubernetes production deployment including infrastructure provisioning, containerization, monitoring, ingress, and Helm packaging.

---

#  Architecture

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

#  AWS Services Used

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

#  Containerization

- Dockerized Frontend
- Dockerized Backend
- Dockerized Mongo Exporter
- Multi-stage Docker builds
- Images stored in Amazon ECR

---

#  Kubernetes Components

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

# Helm Chart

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

#  Monitoring Stack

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

#  Grafana Dashboards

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

#  Security

- IAM Roles
- OIDC Provider
- Kubernetes Secrets
- Private ECR Images
- Least Privilege Access

---

#  CI/CD Ready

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

#  Project Structure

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

#  Technologies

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

#  Deployment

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

#  Screenshots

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

#  Features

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

#  Author

**Mohamed Ashraf**

DevOps Engineer | AWS | Kubernetes | Docker | Helm | Terraform

LinkedIn:
> https://www.linkedin.com/in/mohamed-qebal/

GitHub:
> https://github.com/Mohamed271162

-------
>>>>>>> 5a54f03082860713d25f77d8f633d52ca72a3293
