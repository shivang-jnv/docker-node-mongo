# The Docker Journey: Manual to Cloud Orchestration

This project documents my evolution in containerization, moving from individual container management to professional orchestration and cloud-scale artifact distribution.

## The Journey

### Phase 1: Manual Containerization
I started by deep-diving into **Dockerfiles**. I learned how to package a Node.js application, manage dependencies, and handle networking manually.
- **Tools:** Docker, Node.js
- **Process:** Created Dockerfiles, built images, and manually connected app containers to local MongoDB containers using custom bridge networks.

### Phase 2: Orchestration with Docker Compose
To manage complexity, I transitioned to **Docker Compose**. This allowed me to define and run multi-container applications (Node.js + MongoDB + MongoExpress) with a single command.
- **Tools:** Docker Compose, MongoExpress
- **Process:** Wrote YAML configurations to handle service dependencies, networking, and environment variables automatically.

### Phase 3: Private Registry & Artifact Management
Scaling beyond local development, I implemented a production ready workflow using **Amazon ECR**.
- **Tools:** AWS CLI, Amazon ECR
- **Process:** Provisioned private ECR repositories and pushed optimized Docker images to the cloud for secure sharing.

### Phase 4: Remote Deployment
I moved from "it works on my machine" to "it works on the server."
- **Tools:** EC2/Remote Server, Docker Compose
- **Process:** Logged into the private registry on a remote server, pulled images, and used Docker Compose to spin up the production stack.

### Phase 5: Data Persistence
Finally, I tackled state management; the most critical part of production databases.
- **Tools:** Docker Volumes
- **Process:** Attached managed volumes to MongoDB containers to ensure data survives container restarts and upgrades.

---

## Challenges & Solutions

### 1. MongoDB Exit Code 62 (The "Ghost of Versions Past")
**Issue:** The `mongodb` container would crash immediately with `exitCode: 62` upon restart.
**Root Cause:** Incompatible data residue from a previous MongoDB version stored in the local volume.
**Solution:** Purged the residue and cleaned the data directory, allowing the new version to initialize a fresh, compatible database structure.

### 2. Connection Latency in Mongo-Express
**Issue:** Management UI delays due to DNS resolution failures or incorrect default host configuration.
**Solution:** Explicitly defined the database connection string in the Mongo-Express service using `ME_CONFIG_MONGODB_URL=mongodb://admin:password@mongodb:27017/`, ensuring the UI correctly targets the `mongodb` service host.

---

## Docker Industry Best Practices
Implemented throughout this project to ensure production-grade security and efficiency:

1.  **Use Official Images:** Always start with verified base images.
2.  **Specific Versioning:** Avoid `:latest`; use fixed tags (e.g., `node:18-alpine`) for reproducibility.
3.  **Small-Sized Images:** Utilized **Alpine** and **Slim** variants to reduce attack surface and build times.
4.  **Optimize Layer Caching:** Ordered Dockerfile instructions from least-frequent to most-frequent changes.
5.  **.dockerignore:** Excluded `node_modules` and logs to keep build contexts lean.
6.  **Multi-Stage Builds:** Separated build dependencies from the final runtime to minimize image size.
7.  **Least Privilege:** Configured containers to run as non-root users where possible.
8.  **Vulnerability Scanning:** Integrated checks to identify and mitigate known security risks in dependencies.

---

## Essential Commands

### 1. Build & Push (Registry Workflow)
```bash
# Build and tag
docker build -t node-mongo:1.0 .
```

### 2. Automated Orchestration (Docker Compose)
```bash
# Deploy and destroy the entire stack using Compose
docker compose up -d
docker compose down

# Check service status
docker ps
```

### 3. Manual Container Configuration
```bash
# Create custom bridge network
docker network create mongo-network

# Provision MongoDB container
docker run -d -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  --name mongo --net mongo-network mongo

# Provision Mongo-Express UI
docker run -d -p 8081:8081 \
  -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \
  -e ME_CONFIG_MONGODB_ADMINPASSWORD=password \
  --net mongo-network --name mongo-express \
  -e ME_CONFIG_MONGODB_SERVER=mongo \
  -e ME_CONFIG_MONGODB_URL=mongodb://mongo:27017 mongo-express
```

### 4. Cloud Distribution (Amazon ECR)
```bash
# 1. Authenticate with AWS
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com

# 2. Tag image for ECR
docker tag node-mongo:1.0 <aws_account_id>.dkr.ecr.<region>.amazonaws.com/node-mongo:1.0

# Push to ECR
aws ecr get-login-password | docker login --username AWS --password-stdin <ecr_url>
docker push <aws_account_id>.dkr.ecr.<region>.amazonaws.com/node-mongo:1.0
```

### 2. Orchestration & Volumes
```bash
# Deploy stack with persistence
docker compose up -d

# Verify volume attachment
docker volume ls
docker inspect <container_id> | grep -A 10 "Mounts"
```

---

## Project Tags
- **Category:** `DevOps`
- **Focus:** `Infrastructure Management & Containerization`
