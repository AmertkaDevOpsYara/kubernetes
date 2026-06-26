# ☸️ Kubernetes Services Examples

> **Production-ready Kubernetes manifests, Helm charts, and deployment examples for modern cloud-native applications.**

<p align="center">

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge\&logo=kubernetes\&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge\&logo=docker\&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge\&logo=helm\&logoColor=white)
![License](https://img.shields.io/github/license/AmertkaDevOpsYara/kubernetes?style=for-the-badge)
![Stars](https://img.shields.io/github/stars/AmertkaDevOpsYara/kubernetes?style=for-the-badge)

</p>

---

## 📖 Overview

This repository contains **production-ready Kubernetes deployment examples** for common infrastructure components and applications.

It is designed for:

* 🚀 Learning Kubernetes
* ☁️ Cloud-native deployments
* 🔄 GitOps workflows
* 📦 Helm & Helmfile
* 🏗️ Production environments
* 🛠️ DevOps engineers

---

# 📑 Table of Contents

* Overview
* Repository Structure
* Features
* Supported Services
* Requirements
* Quick Start
* Helm
* Helmfile
* Security
* GitOps
* Contributing
* Roadmap
* License

---

# 📂 Repository Structure

```text
.
├── apps/
│   ├── nginx/
│   ├── redis/
│   ├── postgres/
│   ├── mongodb/
│   ├── rabbitmq/
│   ├── kafka/
│   └── ...
│
├── monitoring/
│   ├── prometheus/
│   ├── grafana/
│   └── loki/
│
├── ingress/
│
├── networking/
│
├── storage/
│
├── helm/
│
├── helmfile/
│
├── scripts/
│
└── docs/
```

---

# ✨ Features

* Kubernetes Manifests
* Deployments
* StatefulSets
* DaemonSets
* Jobs & CronJobs
* ConfigMaps
* Secrets
* Persistent Volumes
* Services
* Ingress
* Horizontal Pod Autoscaler (HPA)
* RBAC
* Network Policies
* Security Contexts
* Resource Requests & Limits
* Liveness & Readiness Probes
* Helm Charts
* Helmfile Support
* GitOps Ready

---

# 📦 Supported Services

| Category      | Services                            |
| ------------- | ----------------------------------- |
| 🌐 Web        | NGINX, Apache, Caddy                |
| 🗄 Database   | PostgreSQL, MySQL, MariaDB, MongoDB |
| ⚡ Cache       | Redis, Memcached                    |
| 📬 Messaging  | RabbitMQ, Kafka, ActiveMQ           |
| 📈 Monitoring | Prometheus, Grafana, Loki, Tempo    |
| 📝 Logging    | Fluent Bit, Elasticsearch           |
| 🚀 CI/CD      | Jenkins, Argo CD, Tekton            |
| 💾 Storage    | MinIO, Longhorn                     |
| 🔐 Security   | Vault, cert-manager                 |
| 🌍 Networking | MetalLB, NGINX Ingress              |

---

# ⚙️ Requirements

* Kubernetes **1.28+**
* kubectl
* Helm 3
* Helmfile *(optional)*
* Docker
* Configured StorageClass
* Ingress Controller *(optional)*

---

# 🚀 Quick Start

Clone the repository:

```bash
git clone https://github.com/AmertkaDevOpsYara/kubernetes.git

cd kubernetes
```

Deploy NGINX:

```bash
kubectl apply -f apps/nginx/
```

Verify:

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

---

# 📦 Example Deployment

```bash
kubectl create namespace demo

kubectl apply -n demo -f apps/postgres/
kubectl apply -n demo -f apps/redis/
kubectl apply -n demo -f apps/nginx/
```

---

# ⛵ Helm

Install

```bash
helm install my-app helm/my-app
```

Upgrade

```bash
helm upgrade my-app helm/my-app
```

Remove

```bash
helm uninstall my-app
```

---

# 📚 Helmfile

Deploy

```bash
helmfile apply
```

Sync

```bash
helmfile sync
```

Destroy

```bash
helmfile destroy
```

---

# 🔐 Security

This repository follows Kubernetes security best practices:

* Run containers as non-root
* Read-only root filesystem
* Least-privilege RBAC
* Resource requests & limits
* Liveness and readiness probes
* Kubernetes Secrets
* Network Policies
* Security Contexts

---

# 🔄 GitOps

Compatible with:

* Argo CD
* Flux CD

Example:

```bash
kubectl apply -f argocd/application.yaml
```

---

# 📚 Documentation

Every service includes:

* Deployment
* Service
* ConfigMap
* Secret
* PersistentVolumeClaim (PVC)
* Ingress
* README
* Example configuration
* Troubleshooting guide

---

# 🤝 Contributing

Contributions are welcome!

```bash
git checkout -b feature/my-service

git commit -m "Add Redis Cluster example"

git push origin feature/my-service
```

Then open a Pull Request.

---

# 🛣️ Roadmap

* [ ] Helm Charts
* [ ] Helmfile Examples
* [ ] Kustomize
* [ ] Argo CD Applications
* [ ] Flux CD Examples
* [ ] Terraform Integration
* [ ] GitHub Actions CI/CD
* [ ] Istio
* [ ] Linkerd
* [ ] Service Mesh
* [ ] Multi-Cluster Examples
* [ ] Security Scanning
* [ ] Backup & Restore
* [ ] Chaos Engineering

---

# 📄 License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

---

# ⭐ Support

If this repository helps you, please consider:

* ⭐ Starring the repository
* 🍴 Forking it
* 🐛 Reporting issues
* 💡 Contributing new examples

Every contribution helps make this project better for the Kubernetes community.
