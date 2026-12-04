# ShopKart – End-to-End DevSecOps CI/CD Pipeline

An end-to-end DevSecOps project demonstrating the automation of application build, security scanning, containerization, image publishing and Kubernetes deployment using modern DevOps tools.

## Project Overview

ShopKart is a three-tier e-commerce web application consisting of:

- **Frontend:** React.js
- **Backend:** Node.js and Express.js
- **Database:** MongoDB

The project focuses on implementing an automated CI/CD workflow using Jenkins, Docker, Kubernetes and security scanning tools.

The objective is to build a repeatable deployment process that integrates source control, code quality analysis, vulnerability scanning, container image management and application deployment.

## Architecture

```text
             Developer
                 |
                 v
              GitHub
                 |
                 v
             Jenkins
                 |
       +---------+----------+
       |                    |
       v                    v
   SonarQube             Trivy
   Code Quality       Security Scan
       |                    |
       +---------+----------+
                 |
                 v
          Docker Build
          /          \
         v            v
    Frontend        Backend
      Image           Image
         \            /
          v          v
             Docker Hub
                 |
                 v
          Kubernetes (K3s)
                 |
        +--------+--------+
        |        |        |
        v        v        v
     Frontend  Backend  MongoDB
        |        |        |
        +--------+--------+
                 |
              Ingress
                 |
                 v
              Users
```

## Technology Stack

| Category | Technologies |
|---|---|
| Source Control | Git, GitHub |
| CI/CD | Jenkins |
| Code Quality | SonarQube |
| Security Scanning | Trivy, OWASP Dependency-Check |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Orchestration | Kubernetes, K3s |
| Application | React.js, Node.js, Express.js |
| Database | MongoDB |
| Infrastructure | AWS EC2, Linux |
| Deployment Configuration | Kubernetes YAML |

## Repository Structure

```text
DevSecOps-ShopKart-3Tier/
│
├── Frontend/
│   ├── public/
│   ├── src/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── package.json
│   └── package-lock.json
│
├── backend/
│   ├── config/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── .env.example
│   ├── package.json
│   └── package-lock.json
│
├── k8s/
│   ├── namespace.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── mongodb-deployment.yaml
│   ├── mongodb-service.yaml
│   ├── mongodb-pvc.yaml
│   ├── ingress.yaml
│   └── seed-job.yaml
│
├── Jenkinsfile
├── .gitignore
└── README.md
```

## Application Architecture

### 1. Frontend

- Developed using React.js.
- Provides the e-commerce user interface.
- Communicates with backend APIs using Axios.
- Runs on port 3000.

### 2. Backend

- Developed using Node.js and Express.js.
- Provides REST APIs for authentication, products and orders.
- Uses JWT-based authentication.
- Connects to MongoDB using Mongoose.
- Runs on port 5000.

### 3. Database

- MongoDB stores application data.
- Kubernetes PersistentVolumeClaim provides persistent storage.
- MongoDB is accessed internally through its Kubernetes Service.

## Docker Implementation

### Frontend Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /src

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### Backend Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["node", "server.js"]
```

### Build Docker Images

Build the frontend image:

```bash
cd Frontend

docker build -t vivek8864/frontend:latest .
```

Build the backend image:

```bash
cd ../backend

docker build -t vivek8864/backend:latest .
```

### Docker Network Configuration

Create a dedicated Docker network:

```bash
docker network create ecommerce-net
```

Run MongoDB:

```bash
docker run -d \
--name mongodb \
--network ecommerce-net \
mongo:8
```

Run the backend:

```bash
docker run -d \
--name backend \
--network ecommerce-net \
-e MONGO_URI=mongodb://mongodb:27017/shopkart \
-p 5000:5000 \
vivek8864/backend:latest
```

Run the frontend:

```bash
docker run -d \
--name frontend \
--network ecommerce-net \
-p 3000:3000 \
vivek8864/frontend:latest
```

### Access the Application

Frontend:

```text
http://localhost:3000
```

Backend:

```text
http://localhost:5000
```

## DevSecOps CI/CD Pipeline

The Jenkins pipeline is designed to automate the following stages:

1. **Checkout:** Pull application source code from GitHub.
2. **SonarQube Scan:** Perform static code quality analysis.
3. **OWASP Dependency-Check:** Identify vulnerable application dependencies.
4. **Trivy Filesystem Scan:** Scan project files for vulnerabilities.
5. **Build Frontend Image:** Create the frontend Docker image.
6. **Build Backend Image:** Create the backend Docker image.
7. **Trivy Image Scan:** Scan Docker images for vulnerabilities.
8. **Docker Hub Login:** Authenticate with the container registry.
9. **Push Frontend Image:** Publish the frontend image.
10. **Push Backend Image:** Publish the backend image.
11. **Deploy Kubernetes Resources:** Apply Kubernetes manifests.
12. **Run Seed Job:** Initialize application demo data.
13. **Update Images:** Update Kubernetes Deployments with the new image tags.
14. **Verify Rollout:** Verify deployment rollout status.

## Kubernetes Deployment

The application uses Kubernetes resources to manage its three-tier architecture.

| Resource | Purpose |
|---|---|
| Namespace | Isolates ShopKart resources |
| Frontend Deployment | Runs frontend replicas |
| Frontend Service | Provides frontend networking |
| Backend Deployment | Runs backend replicas |
| Backend Service | Provides backend networking |
| MongoDB Deployment | Runs the database |
| MongoDB Service | Provides internal database connectivity |
| PersistentVolumeClaim | Requests persistent database storage |
| Ingress | Routes incoming HTTP traffic |
| Job | Initializes demo database data |

## Application Routing

The intended application hostname is:

```text
shopkart.local
```

Ingress routing:

| Path | Destination |
|---|---|
| `/` | Frontend Service |
| `/api` | Backend Service |

## Security Practices

The project incorporates the following security practices:

- Source code quality analysis.
- Dependency vulnerability scanning.
- Filesystem vulnerability scanning.
- Docker image vulnerability scanning.
- Jenkins credentials for external service authentication.
- Environment variable-based application configuration.
- `.gitignore` to prevent accidental secret uploads.
- `.dockerignore` to exclude unnecessary files from Docker build contexts.

## Author

**Vivek**

GitHub: https://github.com/viveks7846-ssh

Project Repository:

https://github.com/viveks7846-ssh/DevSecOps-ShopKart-3Tier

## Original Project Reference

The original ShopKart application source and learning material are based on:

https://github.com/singhnirbhai/shopkart-3-tier-webapp

This repository builds upon the original application with independent DevSecOps pipeline configuration, infrastructure setup, security integration and deployment work.