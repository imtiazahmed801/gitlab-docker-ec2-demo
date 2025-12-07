# 🚀 GitLab CI/CD → Docker → AWS EC2 Deployment Pipeline

A lightweight Node.js web application deployed automatically to AWS EC2 using a GitLab CI/CD pipeline and Docker.

🌐 Project Overview

This project showcases a complete, production-style CI/CD pipeline using:

- GitLab CI/CD for automated builds and deployments
- Docker for containerization
- GitLab Container Registry for image hosting
- AWS EC2 (Ubuntu) for hosting the live application
- Node.js for a lightweight, server-rendered web app

Every push to the main branch triggers a pipeline that:

- Builds a Docker image from the application
- Pushes it to the GitLab Container Registry
- SSHs into an EC2 instance
- Pulls the latest image
- Replaces the running container with zero manual steps

This creates a fully automated, end-to-end deployment workflow similar to what’s used in real DevOps and platform engineering teams.

🏗️ Architecture Diagram

Developer Push → GitLab Repo
        │
        ▼
  GitLab CI/CD Pipeline
        │
        ├── Build Docker Image
        ├── Push to GitLab Container Registry
        │
        ▼
   Deploy Stage (SSH → EC2)
        │
        ├── Login to registry on EC2
        ├── Pull latest image
        ├── Stop old container
        └── Run updated container on port 80
        ▼
   Live Web App on AWS EC2

📁 Structure

.
├── app.js
├── index.html
├── Dockerfile
├── package.json
└── .gitlab-ci.yml

🎯 Key Features

- Automated CI/CD deployment
- Zero manual steps after pushing code
- Secure SSH deployment using GitLab CI variables
- Clean, responsive landing page served via Node.js



<img width="1270" height="1269" alt="Screenshot 2025-12-06 003625" src="https://github.com/user-attachments/assets/5627b21c-5a0b-4c5b-ab5d-1be88c26b9a7" />
