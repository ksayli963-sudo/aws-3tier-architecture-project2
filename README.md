3-Tier Architecture Deployment on AWS 
Project Overview

This project demonstrates how to deploy a production-grade 3-tier architecture on AWS using modern DevOps and cloud best practices.

The architecture is designed to be:

Highly Available
Scalable
Fault Tolerant
Secure
Production Ready

The application consists of:

Frontend Tier → React.js application
Application Tier → Node.js backend API
Database Tier → Amazon Aurora MySQL (Multi-AZ)

This project provides hands-on experience with real-world AWS infrastructure components including Load Balancers, Auto Scaling Groups, EC2 instances, private/public subnets, and database connectivity.

Architecture Diagram
Architecture Components
🌐 Web Tier
React.js frontend
Hosted on EC2 instances
Deployed in Public Subnets
Connected through an Application Load Balancer (ALB)
⚙️ Application Tier
Node.js backend server
Hosted on EC2 instances
Deployed in Private Subnets
Managed using Auto Scaling Group
🛢️ Database Tier
Amazon Aurora MySQL
Multi-AZ deployment for high availability
Placed inside Private Database Subnets
AWS Services Used
Service	Purpose
Amazon VPC	Isolated network environment
Public & Private Subnets	Network segmentation
Internet Gateway	Internet access for public resources
NAT Gateway	Internet access for private resources
EC2	Hosting frontend and backend applications
Application Load Balancer (ALB)	Traffic distribution
Auto Scaling Group (ASG)	Automatic scaling and fault tolerance
Aurora MySQL	Managed relational database
Security Groups	Firewall and access control
IAM Roles	Secure AWS permissions
Route Tables	Traffic routing
Project Architecture
                Internet
                    │
          Application Load Balancer
                    │
         ┌──────────┴──────────┐
         │                     │
    Web Tier EC2         Web Tier EC2
   (React Frontend)     (React Frontend)
         │
         │ API Calls
         ▼
    Internal Load Balancer
         │
   ┌─────┴─────┐
   │           │
App Tier EC2  App Tier EC2
(Node.js API) (Node.js API)
         │
         ▼
   Aurora MySQL Database
      (Multi-AZ)
Features

 Production-grade AWS architecture
 High availability using Multi-AZ deployment
 Fault tolerance with Auto Scaling Groups
 Secure infrastructure using private subnets
 Load balancing across multiple instances
 Scalable frontend and backend tiers
 Real-world DevOps implementation

Tech Stack
Frontend
React.js
Backend
Node.js
Express.js
Database
Amazon Aurora MySQL
Cloud & DevOps
AWS EC2
AWS VPC
AWS ALB
AWS ASG
AWS RDS Aurora
Deployment Steps
1. Create VPC
Configure CIDR block
Create public and private subnets
Attach Internet Gateway
Configure NAT Gateway
2. Configure Security Groups
ALB Security Group
Web Tier Security Group
App Tier Security Group
Database Security Group
3. Launch Web Tier
Deploy React.js application
Configure EC2 instances
Attach instances to ALB
4. Launch Application Tier
Deploy Node.js backend
Configure private EC2 instances
Connect backend with database
5. Setup Aurora MySQL
Create Aurora cluster
Enable Multi-AZ
Configure database subnet groups
6. Configure Auto Scaling
Create launch templates
Configure scaling policies
Attach ASG to load balancer
High Availability & Fault Tolerance

This architecture ensures reliability using:

Multi-AZ database deployment
Auto Scaling Groups
Load Balancers
Multiple Availability Zones
Redundant application instances
Security Best Practices
Private subnets for backend and database
Restricted Security Group access
IAM roles instead of access keys
Controlled inbound/outbound traffic
Database isolation
Learning Outcomes

After completing this project, you will understand:

How real-world AWS infrastructure works
How to deploy scalable applications
How load balancing and auto scaling function
How to design secure cloud architectures
How frontend, backend, and database tiers interact
Future Improvements
Dockerize applications
Deploy using Kubernetes (EKS)
Add CI/CD pipeline using Jenkins/GitHub Actions
Implement Terraform for Infrastructure as Code
Add CloudWatch monitoring and alerts
Conclusion

This project is an excellent hands-on implementation for learning:

AWS Cloud
DevOps fundamentals
Infrastructure design
High availability architecture
Scalable application deployment

It closely resembles how modern production applications are deployed in enterprise environments.

Author

Sayali Sanjay Kambale
AWS & Cloud Enthusiast 
