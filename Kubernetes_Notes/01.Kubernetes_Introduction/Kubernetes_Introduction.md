# KUBERNETES - CONTAINER ORCHESTRATION TOOL.

## Kubernetes is an open-source platform that automates the <mark> deployment, scaling, networking and management of contianerized applications. </mark>

### <mark> Features </mark>
- Run containerized applications consistently.
- Scale up or down automatically based on demand.
- Self-heal and recover from failures.
- Provides networking and load balancing.

### In simple words, Kubernetes is like a manager for your containers, it makes sure your application is always running, connected and ready to serve users.

---

## Container Host: 

- The physical server or virtual machine that runs the operating system (usually Linux) and the container engine (such as Docker or containerd).
-  It provides the actual CPU, memory, storage, and OS kernel that all containers on that machine share.

![alt text](images/01.Container_Host.PNG)
*Figure 1: Container Host.*

## Container Image:

- A static, read-only template or blueprint that packages the application code, runtime, libraries, and dependencies into a single file.
- Images are stored in registries (like Docker Hub) and do not consume CPU or RAM until they are run.

## Container:
- A live, running instance of a container image executing as an isolated process on the container host.
- You can spin up multiple identical containers from a single image, and each gets its own isolated filesystem, network interface, and process space while sharing the host's kernel.

##  A worker node in Kubernetes is essentially a container host managed as part of a cluster. <mark> CONTAINER HOST (The host machine on which containerized applications run.) is-a WORKER NODE (in Kubernetes) </mark>

---



| # | Application Management without K8s | | Application Management with K8s |
| :--- | :--- | :---: | :--- |
| **1.** | Manually deploy containers. | \| | Automatic deployments and rollouts. |
| **2.** | Manually check if containers are running. | \| | Continuous monitoring of container health. |
| **3.** | Manually restart failed containers. | \| | Automatically restart failed containers. |
| **4.** | Manually scale when traffic increases. | \| | Automatically scale based on traffic. |
| **5.** | Manually load balance traffic. | \| | Built-in load balancing and service discovery. |
| **6.** | More chances of downtime and errors. | \| | High availability and self-healing. |

---

## Advantages / Facilities provided by Kubernetes.

1. <mark>Scalability</mark> : Scale up or down automatically based on demand.
2. <mark>High Availability </mark>: Self healing and auto recovery ensures zero downtime.
3. <mark>Load Balancing</mark>: Distributes traffic evenly across healthy pods.
4. <mark>Automation</mark>: Automates deployment, updates, scaling and operations.
5. <mark>Networking</mark>: Built in networking, service discovery and DNS.
6. <mark>Efficient resource use</mark>: Optimal utilization of infrastructure resources.
7. <mark>Portability</mark>: Run workloads consistently across cloud and other environments.