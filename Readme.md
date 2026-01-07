Case Study: The Infinite Deployment Loop 🚀
Project Background

QuickServe is an online food delivery startup that relies on Docker and a CI/CD pipeline for rapid releases. However, deployments frequently fail halfway through with errors like:

❌ Missing environment variables

❌ Port already in use

❌ Old containers still running in production

These recurring issues cause downtime, version mismatches, and unreliable deployments.

Root Cause Analysis — What’s Going Wrong?
1️⃣ Poor Environment Variable Management

Environment variables differ across local, CI, and production environments

Sensitive values (DB URLs, secrets) are missing or hard-coded

CI does not securely inject environment variables

📉 Impact: Apps crash at runtime due to missing or incorrect configs.

2️⃣ Containers Are Not Properly Replaced

Old containers remain active during deployments

No cleanup steps like docker stop or docker rm

Static port assignments cause conflicts when redeploying

📉 Impact: Port clashes and multiple app versions running at once.

3️⃣ Fragile CI/CD Pipeline

Pipeline does not follow a consistent build → test → deploy model

Images are not versioned (only latest used)

Deployment process is not idempotent

📉 Impact: Half-completed deployments and unpredictable outcomes.

4️⃣ Missing Cloud-Native Best Practices

Containers are manually managed on cloud VMs

No orchestration or rollback options

No health checks

📉 Impact: Production becomes unstable and hard to diagnose.

Solution — Fixing the Deployment Loop
✅ Build Containers the Right Way

One app per container

Multi-stage builds for lighter images

Use version tags (e.g., quickserve-api:v1.2.0)

Example:

FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]

✅ Secure & Consistent Environment Variables

Use .env locally (never commit it)

Store secrets in CI/CD tools

Inject environment values at runtime using:

AWS → SSM Parameter Store / Secrets Manager
Azure → Key Vault

✅ Design a Strong CI/CD Flow

Recommended pipeline steps:

Push code to main

Run tests

Build Docker image (with version)

Push to registry

Stop/remove old container

Deploy new version

Run health checks

✅ Clean & Safe Deployment

Remove old containers before deploying:

docker stop quickserve-api || true
docker rm quickserve-api || true


Use a load balancer or reverse proxy

Enable health checks

Recommended Cloud Deployment Options
🔹 AWS (Preferred)

Store images in ECR

Deploy via ECS Fargate or EKS

Secrets via Secrets Manager

Load balancing with ALB

🔹 Azure

Store images in ACR

Deploy using Azure Container Apps or AKS

Manage secrets with Key Vault

Benefits of the New Workflow

✔ Zero-downtime releases
✔ Secure secret handling
✔ Version-controlled deployments
✔ No port conflicts
✔ Automatic rollback & recovery

Final Summary

QuickServe’s deployment chaos stemmed from weak container lifecycle management, inconsistent environment variables, and a brittle CI/CD process. By standardizing Docker practices, using secure secret management, and adopting cloud-native deployment strategies, deployments become consistent, secure, and scalable.

This approach transforms deployments into repeatable, production-ready workflows — every time.
