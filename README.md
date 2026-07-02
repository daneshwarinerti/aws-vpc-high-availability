# 🚀 AWS Highly Available Web Application Infrastructure

A production-style AWS project demonstrating a highly available and scalable web application deployed using **Amazon EC2**, **Application Load Balancer**, and **Auto Scaling Group** within a secure **custom VPC** architecture.

---

## 📖 Project Overview

This project implements a highly available web application architecture following AWS best practices. The application is hosted on Ubuntu EC2 instances running in **private subnets**, while an **Application Load Balancer (ALB)** distributes incoming traffic across multiple Availability Zones. An **Auto Scaling Group (ASG)** automatically maintains the desired number of EC2 instances to ensure high availability and fault tolerance.

---

## 🏗️ Architecture

```text
                         Internet
                             │
                    Internet Gateway
                             │
                ┌─────────────────────┐
                │     Custom VPC      │
                └─────────────────────┘
                   │               │
        Public Subnet A      Public Subnet B
                   │               │
             NAT Gateway      Application
                                  Load Balancer
                                        │
                                 Target Group
                               ┌────────┴────────┐
                               │                 │
                      Private Subnet A   Private Subnet B
                               │                 │
                         Ubuntu EC2        Ubuntu EC2
                               │                 │
                        Auto Scaling Group (ASG)
```

---

## ☁️ AWS Services Used

- Amazon VPC
- Public & Private Subnets
- Internet Gateway
- NAT Gateway
- Elastic IP
- Route Tables
- Security Groups
- Amazon EC2 (Ubuntu)
- Launch Template
- Auto Scaling Group
- Application Load Balancer
- Target Group

---

## ✨ Features

- Custom VPC architecture
- Public and Private subnet design
- Internet access through NAT Gateway
- Secure EC2 deployment in Private Subnets
- Application Load Balancer for traffic distribution
- Auto Scaling Group for automatic instance replacement
- Health checks using Target Groups
- Apache Web Server deployment using User Data
- High Availability across multiple Availability Zones

---

## 🔧 Deployment Steps

1. Create a Custom VPC.
2. Create two Public and two Private Subnets.
3. Attach an Internet Gateway.
4. Configure Public and Private Route Tables.
5. Allocate an Elastic IP.
6. Create a NAT Gateway.
7. Configure Security Groups.
8. Create an Ubuntu Launch Template.
9. Add User Data to install Apache automatically.
10. Create an Application Load Balancer.
11. Create a Target Group.
12. Create an Auto Scaling Group.
13. Verify Target Health.
14. Access the application through the ALB DNS Name.

---



## 🎯 Key Learnings

- Designing secure AWS network architecture
- Configuring Internet Gateway and NAT Gateway
- Creating Public and Private Route Tables
- Deploying EC2 instances in Private Subnets
- Configuring Application Load Balancer
- Implementing Auto Scaling
- Working with Launch Templates
- Troubleshooting Health Checks and Security Groups
- Building highly available cloud infrastructure

---

## 🚀 Future Enhancements

- HTTPS using AWS Certificate Manager (ACM)
- Route 53 custom domain integration
- AWS CloudWatch Monitoring & Alarms
- SNS Email Notifications
- Infrastructure as Code using Terraform
- CI/CD Pipeline using GitHub Actions

---

## 👩‍💻 Author

**Dhaneshwari Nerti**

⭐ If you found this project helpful, feel free to star the repository!
