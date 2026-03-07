# Ephemeral vs Persistent

If you just run the database inside a Pod, your data will be lost when the Pod restarts.

**Solution:**  
Use a **PersistentVolumeClaim (PVC)** to tell Kubernetes to reserve storage on your disk so the data survives Pod restarts.

---

# Tools

## 1. kubelet

The **kubelet** is an agent that runs on every node in the cluster.

### Responsibilities
- Communicates with the Kubernetes control plane (API server)
- Ensures containers (Pods) are running as expected on that node
- Monitors node health and reports status back to the control plane

**Think of it as:**  
The *worker agent* for each machine in your cluster.

---

## 2. kubeadm

**kubeadm** is a tool used to set up a Kubernetes cluster.

### Responsibilities
- Initializes the control plane (master node)
- Joins worker nodes to the cluster
- Generates certificates and configuration files

It **does not run the cluster itself**; it only bootstraps the setup.

**Think of it as:**  
The *installer and cluster orchestrator*.

---

## 3. kubectl

**kubectl** is the command-line interface used to interact with a Kubernetes cluster.

### Common Uses
- Deploy applications

```bash
kubectl apply -f deployment.yml
```
Inspect cluster resources
```bash
kubectl get pods
```

# DB as a Service

Pod IP addresses are **ephemeral**, meaning they change every time a Pod restarts.

A **Kubernetes Service** provides a **stable DNS name** for accessing Pods.  
The database is exposed through a service.
Spring Boot application connects to the database using: jdbc:postgresql://db-service:5432/todo_db

Kubernetes automatically handles the routing to the correct database Pod, even if the Pod restarts or moves to another node.

# How do we ensure your database is resilient in Kubernetes
1.  Deployment: Ensures that if the Postgres process crashes, a new Pod is automatically started (Self-healing).

1.  PVC: Ensures that the new Pod can re-attach to the same data on disk (Persistence).

1.  Service: Ensures the Backend doesn't lose the connection when the Database Pod's IP changes (Service Discovery).

## Understanding accessModes
# Kubernetes Persistent Volume Access Modes

| Mode | Short Name | Real-World Use Case |
|-----|------------|---------------------|
| **ReadWriteOnce** | RWO | Used for **databases** like PostgreSQL or MySQL. Only one node can mount the volume at a time, preventing data corruption. |
| **ReadOnlyMany** | ROX | Used for **static assets or configuration data**. Multiple pods can read the same data (e.g., shared images or libraries), but none can modify it. |
| **ReadWriteMany** | RWX | Used for **shared file systems** like NFS or EFS. Multiple pods can read and write to the same storage (e.g., web servers sharing uploaded files). |
