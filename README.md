# Expense Tracker Application Deployment on AWS

## Project Overview

This project demonstrates the deployment of an Expense Tracker application using a real-world 3-Tier Architecture on AWS.

The application was deployed manually by creating separate servers for:
- Load Balancer
- Frontend
- Backend
- Database

The main goal of this project was to understand how real-world applications are deployed, configured, connected, and troubleshooted before moving towards automation tools.

---

# Architecture Diagram

![Architecture Diagram](./images/architecture-diagram.png)

---

# 3-Tier Architecture

## Load Balancer Layer
- Separate EC2 instance configured as Load Balancer
- Receives user requests
- Routes traffic to frontend server
- Helps in traffic management and request forwarding

## Frontend Layer
- Hosted on separate EC2 instance
- Nginx used as web server
- Serves frontend application to users

## Backend Layer
- Hosted on separate EC2 instance
- Node.js application handles API requests
- Processes business logic

## Database Layer
- MySQL database server
- Stores application data securely

---

# Application Flow

User Request  
↓  
Load Balancer Server  
↓  
Frontend Server (Nginx)  
↓  
Backend API Server (Node.js)  
↓  
Database Server (MySQL)

---

# Technologies Used

- AWS EC2
- Linux
- Nginx
- Node.js
- MySQL
- Git & GitHub

---

# Features Implemented

- Manual Load Balancer setup
- Manual frontend deployment
- Backend API deployment
- Database setup and configuration
- Reverse proxy configuration using Nginx
- Domain mapping
- Server-to-server communication
- Systemd service management
- Troubleshooting production issues

---

# Key Learning Outcomes

This project helped me understand:

- Real-world 3-Tier Architecture
- Load Balancer configuration
- Linux server administration
- Nginx reverse proxy configuration
- Backend and database connectivity
- AWS EC2 management
- Application communication flow
- Troubleshooting deployment issues

One important learning from this project is:

Understanding manual deployment is very important before learning automation tools because it helps in understanding infrastructure fundamentals, troubleshooting problems, and knowing what actually happens behind automation.

Once the basics are clear, automation becomes much easier and more meaningful.

---

# Repository Purpose

This repository is created for:
- Learning DevOps concepts
- Practicing AWS deployments
- Understanding production-style application setup
- Documentation and knowledge sharing

---

# Live Project

http://devops03.online/

---

# Author

Ashwini Basavaraj
