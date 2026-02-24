# 🚀 Cloud-Native Vote Application Deployment on AWS using Kubernetes (Kind) & Argo CD

👨‍💻 **Author:** Yash Sonawane
📍 Pune, India
🔗 GitHub: [https://github.com/yashsonawane25](https://github.com/yashsonawane25)
🌐 Portfolio: [https://yashportfolio-five-sepia.vercel.app/](https://yashportfolio-five-sepia.vercel.app/)

---

## 📌 Project Overview

This project demonstrates a complete GitOps-based Kubernetes deployment pipeline built on an AWS EC2 instance using:

* Kubernetes (Kind Cluster)
* Argo CD (GitOps Continuous Delivery)
* Docker
* Prometheus & Grafana (Observability)
* Redis
* PostgreSQL
* Python, .NET, and Node.js Microservices

The application is a distributed microservices-based voting system deployed and managed using modern DevOps and GitOps principles.

---

## 🏗 Architecture

### Application Flow

1. Users vote via a Python frontend.
2. Votes are temporarily stored in Redis.
3. A .NET worker service processes votes.
4. Votes are persisted into PostgreSQL.
5. A Node.js service displays live results.
6. Argo CD continuously syncs Kubernetes manifests from GitHub.
7. Prometheus and Grafana monitor cluster and application metrics.

---

## 🛠 Infrastructure Setup

### 1️⃣ AWS EC2 Provisioning

* Launched Ubuntu EC2 instance
* Configured Security Groups
* Installed Docker and system dependencies

### 2️⃣ Kubernetes Cluster Setup

* Installed Kind (Kubernetes in Docker)
* Created single-node Kubernetes cluster
* Configured kubectl access

### 3️⃣ GitOps Implementation

* Installed Argo CD in Kubernetes
* Exposed Argo CD UI
* Connected GitHub repository
* Enabled automated sync and self-healing

### 4️⃣ Observability Stack

* Installed Prometheus using Helm
* Installed Grafana dashboards
* Monitored:

  * CPU usage
  * Memory usage
  * Pod health
  * Application performance metrics

---

## ⚙️ Tech Stack

| Layer             | Technology          |
| ----------------- | ------------------- |
| Cloud             | AWS EC2             |
| Container Runtime | Docker              |
| Orchestration     | Kubernetes (Kind)   |
| GitOps            | Argo CD             |
| Monitoring        | Prometheus, Grafana |
| Database          | PostgreSQL          |
| Cache             | Redis               |
| Backend           | .NET                |
| Frontend          | Python              |
| Results Service   | Node.js             |

---

## 🚀 Key DevOps Highlights

* Implemented GitOps model using Argo CD
* Built Kubernetes cluster manually (non-managed service)
* Configured automated deployments with self-healing
* Designed scalable microservices architecture
* Integrated monitoring and observability stack
* Enabled rolling updates and zero-downtime deployments

---

## 📊 Resume-Ready Description

Deployed a distributed microservices-based voting application on AWS EC2 using Kubernetes (Kind) and Argo CD. Implemented GitOps workflow with automated synchronization and self-healing. Integrated Prometheus and Grafana for real-time monitoring and production-grade observability.

---

## 🧠 Learning Outcomes

* Deep understanding of Kubernetes architecture
* Practical GitOps implementation using Argo CD
* Cluster monitoring and troubleshooting strategies
* Microservices orchestration patterns
* Real-world DevOps workflow design

---
## Architecture

![Architecture diagram](k8s-kind-voting-app.png)
![Architecture diagram](draw.png)

## VOTE APP

![Grafana diagram](pole.png)
![Prometheus diagram](db.png)

## Observability

![Grafana diagram](grafana.png)
![Prometheus diagram](prometheus.png)
![Grafana second diagram](grafana2.png)
![Prometheus second diagram](prometheus2.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

---

## 🔥 Why This Project Matters

This project simulates a real production DevOps environment, showcasing:

* Infrastructure provisioning
* Application deployment automation
* Continuous delivery pipeline
* Monitoring and observability
* Cloud-native scalability principles

---

# 👨‍💻 Built & Maintained By

**Yash Sonawane**
DevOps | Cloud | Kubernetes | GitOps

📧 [yashsonawane235@gmail.com](yashsonawane235@gmail.com)
🌐 [https://yashportfolio-five-sepia.vercel.app/](https://yashportfolio-five-sepia.vercel.app/)
🔗 [https://github.com/yashsonawane25](https://github.com/yashsonawane25)
