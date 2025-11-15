# AWS Terraform for Projects - First Architecture

## Overview
This project demonstrates how to deploy a complete AWS environment using Terraform.  
It includes:

- **S3 Bucket**: secure storage for project files  
- **EC2 Instance**: compute resource for hosting applications  
- **MariaDB Database**: relational database for backend services  
- **WordPress Site**: simple web application connected to MariaDB  

The project is modular, uses **Terraform best practices**, and is fully compatible with **AWS Free Tier**.

---

## Features
- Modular design for each AWS service (S3, EC2, MariaDB, WordPress)  
- Infrastructure as Code (IaC) with Terraform  
- Outputs for quick access to resources (EC2 public IP, WordPress URL, S3 bucket name)  
- Secure configuration: IAM roles, VPC, and encryption options recommended  
- Ready for expansion with additional services (CloudWatch, security groups, backups)

---

## Prerequisites
- Terraform >= 1.5  
- AWS account (Free Tier recommended)  
- AWS CLI configured with appropriate credentials  

---

## Repository Structure
aws-terraform/
├── README.md
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── modules/
│ ├── s3/
│ ├── ec2/
│ ├── mariadb/
│ └── wordpress/
└── terraform.tfvars

yaml
Copy code

---

## Usage

1. **Clone the repository**
```bash
git clone https://github.com/<your-username>/aws-terraform.git
cd aws-terraform
Initialize Terraform

bash
Copy code
terraform init
Plan

bash
Copy code
terraform plan
Apply

bash
Copy code
terraform apply
Confirm when prompted

Terraform will provision all resources (S3, EC2, MariaDB, WordPress)

Outputs
After terraform apply, you will get:

EC2 Public IP → access your WordPress server

WordPress URL → visit the deployed site

S3 Bucket Name → for project file storage

Notes
Designed to stay within AWS Free Tier limits

Modular approach allows easy updates or addition of new resources

Use .gitignore for .terraform/ and *.tfstate files to protect sensitive information

License
MIT License. See LICENSE for details.
