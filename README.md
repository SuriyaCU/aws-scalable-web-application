# AWS Scalable & Highly Available Web Application

## Project Overview
This project demonstrates hosting a scalable and highly available website on AWS using core infrastructure services.  
The architecture is designed to automatically handle traffic fluctuations while maintaining availability and monitoring system health.

This project was completed as part of hands-on AWS training.

---

## Architecture Components

### 1. Amazon EC2
- EC2 instances are used to host the web application.
- Instances are launched automatically using a Launch Template.

### 2. Launch Template
- Defines AMI, instance type, security groups, and user data.
- User data installs the web server and deploys website content automatically.

### 3. Auto Scaling Group (ASG)
- Automatically adjusts EC2 instances based on demand.
- Ensures high availability across multiple Availability Zones.
- Integrated with Application Load Balancer.

### 4. Application Load Balancer (ALB)
- Distributes incoming traffic across multiple EC2 instances.
- Provides fault tolerance and health checks.

### 5. Amazon CloudWatch
- Monitors EC2 and Auto Scaling metrics.
- Alarms are created based on system thresholds (e.g., CPU utilization).

### 6. Amazon SNS
- Integrated with CloudWatch alarms.
- Sends email notifications when alarm thresholds are breached.

### 7. Amazon Route 53
- Used for domain management and DNS routing.
- Load Balancer DNS is mapped to a custom domain and `www` subdomain.

---

## Key Features
- High availability using Multi-AZ architecture
- Automatic scaling based on load
- Real-time monitoring and alerts
- Custom domain mapping using Route 53

---

## Documentation
Detailed step-by-step implementation, configuration, and screenshots are available in:  
SURIYA C U AWS PROJECT.docx

---

## Project Type
- Hands-on Training Project
- Learning & Practice Implementation

---

## Disclaimer
This project was implemented as part of a learning program to demonstrate practical understanding of AWS cloud infrastructure and services.
