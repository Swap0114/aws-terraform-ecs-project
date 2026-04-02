\#  AWS Infrastructure Automation using Terraform



\## Project Overview

This project demonstrates how to provision and manage AWS infrastructure using Terraform (Infrastructure as Code) and deploy a containerized application using Amazon ECS with Application Load Balancer.



The architecture is designed to be scalable, highly available, and production-ready.



\---



\##  Tech Stack



\- Terraform (Infrastructure as Code)

\- AWS Services:

&#x20; - ECS 

&#x20; - Application Load Balancer (ALB)

&#x20; - VPC (Virtual Private Cloud)

&#x20; - EC2 (for testing)

&#x20; - Security Groups

\- Docker (Nginx container)





\##  Architecture



User → Application Load Balancer → ECS (Fargate) → Nginx Container



\##  Infrastructure Components



\### 1️⃣ VPC

\- Custom Virtual Private Cloud

\- Isolated network environment



\### 2️⃣ Subnets

\- Public Subnets (for ALB)

\- Private Subnets (for ECS tasks)



\### 3️⃣ Internet Gateway

\- Enables internet access for public resources



\### 4️⃣ Route Tables

\- Routes traffic from public subnet to internet



\### 5️⃣ Security Groups

\- Controls inbound/outbound traffic

\- Allows HTTP (port 80)



\### 6️⃣ Application Load Balancer

\- Distributes traffic across containers

\- Ensures high availability



\### 7️⃣ Target Group

\- Routes requests to ECS tasks

\- Configured with `ip` target type (Fargate compatible)



\### 8️⃣ ECS (Fargate)

\- Runs Docker containers without managing servers

\- Hosts Nginx application



\---



\##  How to Run the Project



\### 1. Clone the repository

1. git clone https://github.com/your-username/aws-terraform-ecs-project.git

cd aws-terraform-ecs-project



2\. Initialize Terraform

terraform init



3\. Plan Infrastructure

terraform plan



4\. Apply Configuration

terraform apply



Access Application



After deployment, copy the ALB DNS URL from AWS and open it in your browser:



http://<your-alb-dns>



You should see the Nginx welcome page.



\##Challenges Faced \& Solutions

🔹 Issue: ALB requires multiple subnets



✔ Solution: Added subnets in multiple Availability Zones



🔹 Issue: Target group mismatch (instance vs ip)



✔ Solution: Changed target type to ip for Fargate compatibility



🔹 Issue: Target group not attached to ALB



✔ Solution: Fixed listener configuration and dependencies



🔹 Issue: Terraform state conflicts



✔ Solution: Cleaned state and recreated resources properly



&#x20;Key Learnings

Infrastructure as Code using Terraform

AWS networking (VPC, subnets, routing)

ECS Fargate deployment

Load balancing with ALB

Debugging real-world cloud issues



👨‍💻 Author

Swaroop Suryawanshi

Aspiring DevOps Engineer 

