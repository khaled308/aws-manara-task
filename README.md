# AWS Highly Available & Scalable Architecture

This repository contains the design and documentation of a **highly available, fault-tolerant, and scalable web application architecture on AWS**.

The architecture ensures **scalability, reliability, and security** by using multiple AWS services like **VPC, Auto Scaling Groups, Load Balancers, Security Groups, CloudWatch, and SNS**.

---

## 📌 Architecture Overview

![AWS Architecture](./aws.jpg)

### Components:

- **Region & VPC**
  - Isolated virtual network for all AWS resources.
- **Availability Zones**
  - Two AZs for high availability and fault tolerance.
- **Subnets**
  - **Public Subnets** → for load balancers / web servers.
  - **Private Subnets** → for application servers and databases.
- **Internet Gateway**
  - Connects the VPC to the internet for inbound/outbound traffic.
- **Load Balancer**
  - Distributes incoming traffic across multiple instances in different AZs.
- **Auto Scaling Groups**
  - Dynamically scale EC2 instances based on demand.
- **Application Servers**
  - Run inside private subnets for added security.
- **Database Layer**
  - Secured in private subnets, accessible only by application servers.
- **Security Groups**
  - Act as firewalls at each layer (Web/App/DB).
- **CloudWatch**
  - Monitors performance metrics (CPU, memory, latency).
- **SNS**
  - Sends notifications when CloudWatch alarms are triggered.

---

## 🚀 Features

- **High Availability** – Multi-AZ deployment.
- **Scalability** – Auto Scaling adapts to workload changes.
- **Security** – Separation of public/private subnets with security groups.
- **Monitoring & Alerts** – CloudWatch alarms with SNS notifications.
- **Fault Tolerance** – Resilient against AZ failures.

---

## 🔄 Traffic Flow

1. User request enters via **Internet Gateway** → **Load Balancer** (public subnet).
2. Load Balancer routes traffic to **EC2 instances** in Auto Scaling Groups (private subnets).
3. Application servers communicate with the **database** in private subnets.
4. **CloudWatch** monitors system health and triggers **SNS** alerts when thresholds are reached.

---

## 📂 Repository Structure

```bash
.
├── aws.jpg              # Architecture diagram
├── README.md            # Documentation
```
