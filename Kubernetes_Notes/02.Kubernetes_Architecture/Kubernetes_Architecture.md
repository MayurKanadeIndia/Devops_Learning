# Kubernetes Architecture: What Happens on `kubectl apply -f deployment.yaml`

> **Core Principle:** Control-plane components and kubelets coordinate exclusively through the **kube-apiserver**. Only the API server communicates directly with **etcd**.

![alt text](images/kubernetes_architecture.png)

---

## 🏗️ Architecture Overview

| Plane / Node | Component | Role in This Flow |
| :--- | :--- | :--- |
| **Client** | `kubectl` | Reads `deployment.yaml` (`replicas: 3`) and sends an HTTPS request to the cluster. |
| **Control Plane** | `kube-apiserver` | Acts as the cluster's front door; handles security, validation, and state coordination. |
| **Control Plane** | `etcd` | Distributed key-value store that persists the desired and actual state of the cluster. |
| **Control Plane** | `kube-controller-manager` | Runs control loops (`Deployment` & `ReplicaSet` controllers) to reconcile desired state. |
| **Control Plane** | `kube-scheduler` | Watches for unscheduled Pods and assigns them to optimal worker nodes. |
| **Worker Node 1** | *Filtered Out* | Excluded during scheduling due to insufficient unreserved CPU/memory. |
| **Worker Node 2** | `kubelet` | Node agent that watches for Pods assigned to its node and ensures they run. |
| **Worker Node 2** | `Container runtime` | Pulls images and runs containers via CRI (e.g., `containerd`, `CRI-O`). |
| **Worker Node 2** | `kube-proxy` | Manages network rules for Service routing *(not directly involved in Pod creation)*. |

---

## 🔄 Step-by-Step Execution Sequence

### Phase 1: Request Ingestion & Persistence
1. **API Request:** `kubectl` parses `deployment.yaml` and sends an HTTP `POST` request to `/apis/apps/v1/namespaces/default/deployments`.
2. **API Server Admission Pipeline:** `kube-apiserver` processes the request through five sequential gates:
   * **Authentication:** Verifies client identity (*"Who are you?"*).
   * **Authorization (RBAC):** Checks permissions (*"Are you allowed?"*).
   * **Mutating Admission:** Injects default values or sidecars if configured.
   * **Schema Validation:** Ensures the manifest conforms to the Kubernetes API schema.
   * **Validating Admission:** Enforces custom cluster policies.
3. **State Storage & Client Ack:** `kube-apiserver` persists the Deployment object to `etcd` and responds to `kubectl` with `201 Created: "deployment.apps/web created"`.

### Phase 2: Reconciliation (Controllers)
4. **Deployment Reconciliation:** The **Deployment controller** (inside `kube-controller-manager`) detects the new Deployment via its API server watch and creates a **ReplicaSet** object (stored in `etcd` via the API server).
5. **ReplicaSet Reconciliation:** The **ReplicaSet controller** detects the new ReplicaSet and creates **3 Pod objects** in `etcd` (initially in a `Pending` state with no `nodeName` assigned).

### Phase 3: Scheduling
6. **Watch Unscheduled Pods:** `kube-scheduler` detects the 3 unscheduled Pods (`spec.nodeName == ""`) via its watch on `kube-apiserver`.
7. **Filter, Score & Bind:** 
   * **Filter:** Worker Node 1 is eliminated due to insufficient CPU/memory.
   * **Score:** Worker Node 2 is selected as the best fit.
   * **Bind:** The scheduler updates each Pod's `spec.nodeName` to `node-2` via the API server.

### Phase 4: Execution on Worker Node
8. **Node Watch:** The `kubelet` on Worker Node 2 receives notification via its watch that 3 Pods have been bound to its node.
9. **Container Runtime Execution (CRI):** `kubelet` instructs the Container Runtime (`containerd` / `CRI-O`) to:
   * Create the Pod sandbox and configure CNI networking.
   * Pull required container images (if not cached locally).
   * Create and start the containers for `Pod 1`, `Pod 2`, and `Pod 3`.
10. **Status Reporting:** Once containers are healthy, `kubelet` reports the `Running` status back to `kube-apiserver`, which updates the final state in `etcd`.

---

## 💡 Key Takeaways for Quick Revision
* **Declarative & Asynchronous:** `kubectl` returns `201 Created` as soon as the Deployment is saved in `etcd`—before any containers actually start.
* **Watch-Driven Architecture:** Components do not call each other directly; they react to state changes published by `kube-apiserver`.
* **Hub-and-Spoke Communication:** `kube-apiserver` is the single source of truth gateway; `etcd` is completely isolated from controllers, schedulers, and worker nodes.

---

## 📌 End-to-End Flow Summary

```text
kubectl ──(1-3)──▶ kube-apiserver ◀──▶ etcd (Deployment stored)
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
    Controllers     Scheduler        kubelet (Worker Node 2)
       (4-5)          (6-7)           (8-10)
    Creates RS     Binds Pods      Calls CRI Runtime ──▶ Pods Running
    & 3 Pods       to node-2
```

**In short:**
1. **Submit & Store:** `kubectl` sends the manifest to `kube-apiserver`, which validates it, saves the **Deployment** in `etcd`, and confirms creation.
2. **Reconcile:** The **Deployment** and **ReplicaSet** controllers react to state changes by creating a ReplicaSet and **3 unscheduled Pods**.
3. **Schedule:** `kube-scheduler` filters out resource-constrained nodes (Node 1) and binds the Pods to **Worker Node 2**.
4. **Run & Report:** `kubelet` on Node 2 instructs the **Container Runtime** to spin up the containers, then reports the `Running` status back to `etcd` via the API server.
