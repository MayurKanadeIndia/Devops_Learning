# Kubernetes Lab & Cluster Setup Cheat Sheet

## At-a-Glance Comparison

| Tool | Type & Architecture | Setup & Footprint | Best Use Case | Key Trade-Offs (Pros & Cons) |
| :--- | :--- | :--- | :--- | :--- |
| **Kubeadm** | **Self-Managed K8s**<br>Runs directly on Linux VMs or bare-metal servers. | **Heavy / Slow**<br>Requires multi-VM setup (2+ CPUs, 2GB+ RAM per node). | • Deep K8s internals & CKA exam prep<br>• On-prem / air-gapped production<br>• Strict compliance & custom control planes | **+ Pros:** Full control, zero vendor lock-in, runs anywhere.<br>**- Cons:** High operational overhead; manual upgrades, networking (CNI), & etcd backups. |
| **EKS / AKS / GKE** | **Cloud-Managed K8s**<br>Cloud provider hosts Control Plane; you manage/pay for Worker Nodes. | **Fast / Cloud-Hosted**<br>Zero local RAM needed; billed per hour + node compute. | • Enterprise production workloads<br>• Teams focusing on apps rather than infra<br>• Auto-scaling & cloud-native integrations | **+ Pros:** Managed HA control plane, auto-upgrades, built-in IAM/LB.<br>**- Cons:** Vendor lock-in, limited control plane customization, costly at scale. |
| **Minikube** | **Local All-in-One K8s**<br>Runs inside a VM (VirtualBox/Hyper-V) or Docker container. | **Medium**<br>Needs ~2 CPUs, 2GB–4GB RAM; slower startup than kind/k3d. | • Beginners learning core K8s features<br>• Offline local development<br>• Testing built-in addons (Ingress, Dashboard) | **+ Pros:** Supports almost all upstream K8s features, works offline, supports multi-node.<br>**- Cons:** Heavier on laptop battery/RAM; not meant for production. |
| **kind**<br>*(K8s in Docker)* | **Containerized K8s**<br>Each K8s node runs as a separate Docker container. | **Fast / Lightweight**<br>Spins up in ~30 seconds; requires Docker installed. | • **CI/CD pipelines** (GitHub Actions/GitLab CI)<br>• Fast multi-node cluster testing<br>• Testing upstream K8s releases | **+ Pros:** Rapid cluster creation/teardown, true multi-node simulation, CI-friendly.<br>**- Cons:** Ephemeral (not for prod), relies on Docker networking. |
| **K3s** | **Lightweight Production K8s**<br>Single binary (<100MB); uses SQLite (or embedded etcd for HA). | **Ultra-Light**<br>Runs on 512MB–1GB RAM; supports ARM & x86. | • **Edge computing, IoT, & Raspberry Pi**<br>• Small-to-medium production clusters<br>• Low-resource cloud VMs | **+ Pros:** CNCF certified, low CPU/RAM, built-in Traefik Ingress & ServiceLB.<br>**- Cons:** Strips legacy/cloud-provider drivers; fewer heavy enterprise add-ons. |
| **k3d** | **Containerized K3s**<br>Runs lightweight K3s nodes inside Docker containers. | **Ultra-Fast / Tiny**<br>Spins up multi-node clusters in ~10 seconds. | • Local microservice development<br>• Fast CI/CD integration testing<br>• Running multiple isolated clusters on one laptop | **+ Pros:** Lowest resource usage of any local multi-node tool; fast reset.<br>**- Cons:** Requires Docker; minor differences from full upstream K8s. |

---

## Memory Hooks: Which One Should I Pick?

* **"I want to learn how K8s breaks and fix it myself" / CKA Exam** $\rightarrow$ **Kubeadm**
* **"I am deploying a real company app in the cloud"** $\rightarrow$ **GKE / EKS / AKS**
* **"I am learning K8s basics on my laptop for the first time"** $\rightarrow$ **Minikube**
* **"I need a fast multi-node cluster inside a CI/CD pipeline"** $\rightarrow$ **kind**
* **"I am deploying K8s on a tiny Linux VM, IoT device, or Edge server"** $\rightarrow$ **K3s**
* **"My laptop has low RAM, and I need a fast local multi-node cluster"** $\rightarrow$ **k3d**

---

## Quick-Start Cheat Commands

```bash
# 1. Minikube (Start local cluster with 2 nodes)
minikube start --nodes 2 -p local-lab

# 2. kind (Create multi-node cluster from config)
kind create cluster --name ci-cluster

# 3. K3s (Install lightweight K8s on Linux in 1 command)
curl -sfL https://k3s.io | sh -

# 4. k3d (Create a 3-worker cluster in Docker)
k3d cluster create dev-cluster --agents 3
```

---

![alt text](images/K8s_Use_Case_Environment_Selection.jpg)