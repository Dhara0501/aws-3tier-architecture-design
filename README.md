# Designing a Secure 3-Tier Web Application on AWS

## 📌 Introduction
This project explains the architecture design of a secure 3-tier web application using Amazon Web Services (AWS).

## 🏗 Architecture Overview
A 3-tier architecture includes:
1. Presentation Layer (Frontend)
2. Application Layer (Backend)
3. Database Layer

## 🔹 AWS Services Used

- Amazon S3 – Hosts frontend static website
- Amazon EC2 – Runs backend application
- Amazon RDS – Stores database securely
- Amazon VPC – Provides network isolation
- Public and Private Subnets – For security separation
- Security Groups – Control inbound and outbound traffic
## 🔐 Security Design

- EC2 deployed in public subnet
- RDS deployed in private subnet
- Security Groups restrict unauthorized access
- Internet Gateway allows public access to frontend

## 📊 Conclusion

This architecture ensures scalability, availability, and security for cloud-based applications.
