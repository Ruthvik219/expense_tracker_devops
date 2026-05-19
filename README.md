# Expense Tracker (DevOps Deployment Project)

This project demonstrates how a simple web application can be containerized and deployed using modern DevOps tools like Docker, Docker Compose, and Kubernetes.

\---

## 🚀 Overview

The application is a basic expense tracker built using HTML and served using Nginx. The primary focus of this project is not the application logic, but the deployment pipeline and container orchestration.

It showcases how a static web application can be:

* Containerized using Docker
* Managed using Docker Compose
* Deployed and scaled using Kubernetes

\---

## 🛠️ Technologies Used

* HTML (Frontend)
* Nginx (Web Server)
* Docker (Containerization)
* Docker Compose (Multi-container setup)
* Kubernetes (Deployment \& Service orchestration)

\---

## 🐳 Docker Usage

### Build Image

docker build -t expense-tracker .

### Run Container

docker run -p 8080:80 expense-tracker

\---

## 📦 Docker Compose

To run using Docker Compose:

docker-compose up

\---

## ☸ Kubernetes Deployment

### Apply Deployment

kubectl apply -f deployment.yaml

### Apply Service

kubectl apply -f service.yaml

### Check Pods

kubectl get pods

\---

## 🌐 Access Application

After deployment, access the application via:

http://localhost:8080

\---

## 🎯 Purpose of the Project

This project is designed to demonstrate:

* Containerization of applications
* Image building and tagging
* Multi-container orchestration
* Kubernetes deployment and service exposure

\---

## 📸 Screenshots

!\[alt text](preview.png)

\---

## 🔥 Key Learning Outcomes

* Understanding Dockerfile and container lifecycle
* Working with Docker Compose
* Deploying applications on Kubernetes
* Managing services and scaling
* 

