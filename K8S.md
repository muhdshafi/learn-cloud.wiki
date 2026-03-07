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
