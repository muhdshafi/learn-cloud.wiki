# Terms

## 1. Containers
**Runtime view:** Shows your active processes.

**Concept:** These are the living instances of your images.

**Lead Engineer Perspective:**  
In this view, you can see container logs and resource usage (CPU/RAM). In a production Kubernetes (K8s) environment, you wouldn't manage these manually; you'd use `kubectl logs` or a logging stack (like ELK), but locally, this is your primary debugging dashboard.

---

## 2. Images
**Local Registry:** This is where your images are stored.

**Concept:** The "blueprints" or read-only templates used to create containers.

**Lead Engineer Perspective:**  
This is where you manage versions (tags). When you run `docker build` for your Spring Boot app, the result lands here. Keep an eye on image sizes—smaller images (using Alpine or distroless bases) lead to faster deployments in K8s.

---

## 3. Volumes
**Persistent Storage:** Keeps data outside ephemeral containers.

**Concept:** Containers are ephemeral (data is lost when they stop). Volumes allow data to persist outside the container.

**Lead Engineer Perspective:**  
For your RDB (PostgreSQL) setup, you must use a volume. Without it, every time your K8s pod restarts, your login database would be wiped clean. In K8s, these map to PersistentVolumes (PV) and PersistentVolumeClaims (PVC).

---

## 4. Kubernetes
**Orchestration Dashboard:** Shows the state of your cluster.

**Concept:** Displays the Pods, Deployments, and Services running on the internal cluster you are trying to enable.

**Lead Engineer Perspective:**  
This section remains empty until you enable the cluster in settings. Once active, it provides a high-level GUI for what `kubectl` sees. Useful for a quick visual check on whether your "Simple Login" pods are crashing or running.

---

## 5. Builds
**BuildKit History:** Tracks the progress and cache of your builds.

**Concept:** Monitors Docker build commands and layer caching.

**Lead Engineer Perspective:**  
Modern Docker uses BuildKit. This section helps you debug why a build is slow. As a lead, you care about layer caching—if you structure your Dockerfile correctly (e.g., copying `pom.xml` before the code), your builds will be significantly faster.