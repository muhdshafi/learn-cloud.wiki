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

# Fire up the Database
``` bash
docker run --name todo-db -e POSTGRES_PASSWORD=my-secret-pw -e POSTGRES_DB=todo_db -p 5432:5432 -d postgres:15-alpine
```

### Anatomy of the Command

| Component | Flag | Purpose |
|-----------|------|---------|
| `docker run` | The Action | Tells Docker to create and start a new container. |
| `--name todo-db` | The Identifier | Gives the container a specific name so you don't have to use a random ID (like `a1b2c3d4`). |
| `-e POSTGRES_PASSWORD=...` | Env Variable | Injects a "Secret." Postgres requires a password to initialize the internal database. |
| `-e POSTGRES_DB=todo_db` | Env Variable | Tells Postgres to create a database named `todo_db` automatically on startup. |
| `-p 5432:5432` | Port Mapping | Host:Container. Maps your PC's port `5432` to the container's `5432`. This is how your Spring Boot app "sees" the DB. |
| `-d` | Detached Mode | Runs the container in the background so it doesn't lock up your terminal. |
| `postgres:15-alpine` | The Image | Uses version `15` of Postgres. "Alpine" means it's a super-lightweight Linux version (saves disk space). |

## Test DB on docker
Go to Exec tab of container, execute the command
```
psql -U postgres -d todo_db
```

### Anatomy of the Command

| Component | Meaning | Function |
|-----------|---------|----------|
| `psql` | The Client | This is the terminal-based front-end for PostgreSQL. It sends your queries to the server and displays the results. |
| `-U postgres` | The User | Specifies the database user name to connect as. `postgres` is the default **superuser** created when the database is installed. |
| `-d todo_db` | The Database | Tells the client which specific database inside the server you want to open. A single PostgreSQL server can hold many different databases. |

## Fire a LLM Model
``` bash
docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```
## Docker Command Breakdown (Ollama Container)

### 1. The Core Flags

| Component | Description |
|-----------|-------------|
| `docker run` | The instruction to create and start a new container from an image. |
| `-d` (Detached) | Runs the container in the background. Without this, your terminal would be locked to the Ollama logs, and the container would stop when you close the terminal window. |
| `--name ollama` | Assigns a human-readable name to the container. This allows you to run commands like `docker exec -it ollama ...` instead of using a random container ID like `a1b2c3d4`. |

---

### 2. Port Mapping (`-p 11434:11434`)

| Part | Meaning |
|-----|---------|
| **Host Port (Left)** | The port on your actual computer. |
| **Container Port (Right)** | The port inside the Docker container where Ollama listens. |

**Why it matters**

Your Spring Boot `application.properties` uses:http://localhost:11434/


This flag tells Docker:

> When something hits port `11434` on my laptop, send it directly to the Ollama engine inside the container.

---

### 3. Volume Persistence (`-v ollama_data:/root/.ollama`)

| Component | Description |
|-----------|-------------|
| `ollama_data` | A named Docker volume managed by Docker. |
| `/root/.ollama` | The internal folder where Ollama stores downloaded LLM models. |

**Why it matters**

LLM models (like **Llama 3** or **Phi-3**) are several gigabytes in size.

Without this volume:

- Stopping or removing the container would delete all downloaded models.

With this volume:

- Your models stay safely stored on your hard drive.
- Containers can be recreated without re-downloading models.

---

### 4. The Image (`ollama/ollama`)

| Component | Description |
|-----------|-------------|
| `ollama/ollama` | The official Docker image from Docker Hub containing the Ollama runtime and all required Linux dependencies. |

## Pull lllama model
```
docker exec -it ollama ollama pull llama3
```
## Database vs AI Model Setup

### 1. Database vs. AI Model: The Key Difference

| Component | Explanation |
|-----------|-------------|
| **PostgreSQL (The Database)** | When you run the Postgres container, the database engine is ready immediately. You don't need to download a predefined table structure because you define the schema yourself using SQL. |
| **Ollama (The AI Engine)** | Ollama starts as an empty shell. Unlike databases, AI models (such as Llama 3) are multi-gigabyte binary files that must be downloaded from a remote registry (the Ollama Library) before the engine can process requests. |

---

### 2. Why `docker exec` for the Pull?

In this setup, we use `docker exec` because the official Ollama container image does not know which AI model you want to use when it starts.

| Approach | Description |
|----------|-------------|
| **Database Approach** | Databases are usually configured at container startup using environment variables such as `POSTGRES_PASSWORD` or `POSTGRES_DB`. |
| **AI Model Approach** | With Ollama, we run a command like `docker exec ollama ollama pull <model>` to download the model at runtime and store it in the persistent volume created for the container. |

---

### Key Idea

- **Database containers** → Start ready; you define the schema.
- **AI containers** → Start empty; you download the model separately.


## Docker Build Compose

### 1. Monorepo Project Structure
Maintain a clean separation of concerns within a single root folder.

Root: Contains docker-compose.yml and shared configurations.

TODO-BE: Spring Boot application (Java, Maven).

TODO-UI: Angular frontend (Node.js, Nginx).

### 2. Multi-Stage Dockerfiles (Best Practice)
Use multi-stage builds to separate the "Build" environment from the "Runtime" environment for smaller, more secure images.

Spring Boot: Build with maven:3.9.6-eclipse-temurin-17, then run using a slim eclipse-temurin:17-jre image.

Angular: Build with node:20, then serve static assets using nginx:alpine.

### 3. Strategic Configuration (Spring Profiles)
Avoid hardcoding hostnames. Use Spring Profiles to switch between local and containerized environments.

application-dev.properties: Uses localhost for IDE-based development.

application-prod.properties: Uses Docker Service Names (e.g., jdbc:postgresql://postgres-db:5432/tododb).

Activation: Set SPRING_PROFILES_ACTIVE=prod in the docker-compose.yml.

### 4. Orchestration Logic (docker-compose.yml)
Build Context: Map build: ./TODO-BE and build: ./TODO-UI to their respective folders.

Service Healthchecks: Use healthcheck to ensure the Backend waits for the Database and AI model to be fully functional before starting.

Postgres: Use pg_isready.

Ollama: Check if the model is loaded using ollama list | grep llama3.

Volumes (Persistence):

pgdata: Internal volume for database records.

ollama_data: Use external: true if you want to link to a pre-existing 5GB Llama 3 download.

### 5. Key Automation Commands
Build & Start: 
```
docker-compose up --build
```

Clean Up:  (Removes containers/networks but keeps volumes).
```
docker-compose down
```

Full Reset (Deletes volumes—use with caution!).
```
docker-compose down -v
```

## CORS

### 1. The Application Level (Spring Boot Global Config)
This is the most common way to handle CORS within a Java microservice. You define a WebMvcConfigurer bean to apply rules across the entire application.

How: Create a @Configuration class that implements addCorsMappings.

Best For: Development environments or standalone APIs.

Pros: Easy to version control with your code; allows for dynamic origin loading via @Value environment variables.

Cons: Every microservice must repeat this configuration; slight overhead as Spring must process these headers for every request.

### 2. The Infrastructure Level (Reverse Proxy / Nginx)
This is the "Lead Engineer" choice for production. You place an Nginx container in front of your App and UI.

How: Use Nginx to "alias" the backend. For example, http://localhost/api points to the backend, and http://localhost/ points to the frontend.

Best For: Production, Docker Compose, and Kubernetes.

Pros: Zero CORS issues because the browser sees a single origin; better performance; centralized SSL termination.

Cons: Requires managing an extra configuration file (nginx.conf).

### 3. The Annotation Level (@CrossOrigin)
A "quick and dirty" method where you place an annotation directly on your RestControllers.

How: Add @CrossOrigin(origins = "http://localhost:4200") above your class or method.

Best For: Testing a single endpoint or very small projects.

Pros: Extremely fast to implement.

Cons: High maintenance; easy to forget an endpoint; leads to "Configuration Drift" (inconsistent security across the app).

### 4. The Gateway Level (API Gateway)
In a large microservices mesh (Spring Cloud Gateway or AWS API Gateway), CORS is handled at the entry point of the entire cluster.

How: Configure CORS filters at the Gateway level so individual microservices don't even know CORS exists.

Best For: Large-scale enterprise architectures.

Pros: Centralized security policy; microservices stay "clean" and focused only on business logic.

Cons: Requires an API Gateway infrastructure.

## Orchestration vs. Choreography

In distributed systems and microservice architectures, two common coordination patterns are **orchestration** and **choreography**.

**Orchestration** relies on a centralized controller that manages how services interact and when they start. In this model, a central configuration or service acts like a **conductor**, directing each component of the system. For example, **Docker Compose** uses a `docker-compose.yml` file to define service dependencies, startup order, networking, and environment configuration. The orchestration layer ensures that services such as databases, backends, and supporting components are started and connected correctly.

**Choreography**, on the other hand, is a decentralized approach where services operate independently and communicate through **events or messages**. Instead of a central controller dictating the flow, each service reacts to events emitted by other services. Messaging systems such as **RabbitMQ** or **Kafka** are commonly used to implement this pattern, enabling loosely coupled and event-driven architectures.

For most standard web applications, **orchestration is the preferred pattern**, as it simplifies service management and deployment. Choreography is more commonly used in **large-scale microservice ecosystems** where event-driven communication provides greater flexibility and scalability.

## Monorepo vs Polyrepo 

### 1. When Polyrepo (Separate Repos) is Better
This is likely what you are used to in large enterprise environments.

Independent Scaling: The Frontend team can deploy 10 times a day without touching the Backend repo.

Access Control: You can give a Junior Frontend dev access to the Angular repo without showing them the sensitive Java Backend logic.

Build Times: CI/CD pipelines are faster because they only build one small artifact, not the whole stack.

### 2. When Monorepo (Single Repo) is Better
This is often favored by high-velocity teams (and companies like Google or Meta).

Atomic Changes: If you change a field name in the Database, you update the JPA Entity (Backend) and the TypeScript Interface (Frontend) in one single commit. You never have "version mismatch" bugs.

Infrastructure Sync: Your docker-compose.yml lives with the code it runs. If you change a port in the Backend, you immediately update the Compose file in the same PR.

Simplified Onboarding: A new dev runs git clone once, then docker-compose up, and they have the entire environment.

## Create Schema file from existing DB generated by Hibernate

``` bash
 docker exec archivist-db pg_dump -U postgres -d archivist_db --schema-only > init.sql
```

