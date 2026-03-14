# Prospect_Webpage
# Terraform AWS Web Application Infrastructure

## Overview
This project uses *Terraform* to provision AWS infrastructure for hosting a simple web application.

The infrastructure created includes:

- VPC (Virtual Private Cloud)
- Public Subnets
- Internet Gateway
- Route Tables
- Application Load Balancer (ALB)
- EC2 Instances
- Security Groups
- Target Groups
- Route53 DNS Records

The EC2 instances automatically install *Nginx* and deploy a sample web application from GitHub.

---

## Architecture

Internet  
│  
▼  
Route53 (learn4.shop / www.learn4.shop)  
│  
▼  
Application Load Balancer  
│  
▼  
Target Group  
│  
▼  
EC2 Instances (Nginx Web Servers)  
│  
▼  
Public Subnets  
│  
▼  
VPC (10.28.0.0/16)  
│  
▼  
Internet Gateway  

---

## Infrastructure Components

### 1. VPC
Creates a Virtual Private Cloud.

- CIDR Block: 10.28.0.0/16
- DNS Hostnames enabled

Example Tag:


Name = Learning-PROD
Env  = PROD


---

### 2. Public Subnets

Three public subnets are created in different availability zones.

Example CIDR blocks:


10.28.1.0/24
10.28.2.0/24
10.28.3.0/24


Availability Zones:


us-east-1a
us-east-1b
us-east-1c


---

### 3. Internet Gateway

An Internet Gateway is attached to the VPC to allow internet access.

---

### 4. Route Table

A public route table is created with the following route:


0.0.0.0/0 → Internet Gateway


The route table is associated with all public subnets.

---

### 5. Application Load Balancer

An *Application Load Balancer (ALB)* distributes traffic to EC2 instances.

Configuration:

- Type: Application Load Balancer
- Protocol: HTTP
- Port: 80

---

### 6. Target Group

The target group registers EC2 instances.

Configuration:


Port: 80
Protocol: HTTP
Health Check Path: /


---

### 7. EC2 Instances

EC2 instances are launched in the public subnets.

Configuration:

- AMI: ami-0ecb62995f68bb549
- Instance Type: t2.micro
- Key Pair: Tulasi

Instance count depends on environment:


DEV  → 3 instances
PROD → 2 instances


---

### 8. User Data Script

During instance launch:

- Nginx is installed
- Git is installed
- Web application is cloned from GitHub

Repository used:


https://github.com/VaraLakshmiTulasi/web_application.git


Application files are copied to:


/var/www/html/


Each server displays its instance name on the web page.

---

### 9. Security Groups

#### ALB Security Group

Allows:


HTTP (80) from anywhere


---

#### EC2 Security Group

Allows:


HTTP (80) from ALB
SSH (22) from anywhere
All outbound traffic


---

### 10. Route53 DNS

Two DNS records are created.

Domain:


learn4.shop


Records:


learn4.shop
www.learn4.shop


Both records point to the *Application Load Balancer*.

---

## Terraform Variables

| Variable | Description | Example |
|--------|-------------|--------|
| vpc_name | Name of the VPC | Learning |
| cidr_block | VPC CIDR | 10.28.0.0/16 |
| public_subnets_cidr | Public subnet CIDR blocks | 10.28.1.0/24 |
| azs | Availability zones | us-east-1a |
| IGW_name | Internet Gateway name | Learning_IGW |
| imagename | EC2 AMI ID | ami-0ecb62995f68bb549 |
| key_name | EC2 key pair | Tulasi |
| env | Environment | PROD |
| instance_type | EC2 instance type | t2.micro |

---

## Example terraform.tfvars

hcl
vpc_name            = "Learning"
cidr_block          = "10.28.0.0/16"
public_subnets_cidr = ["10.28.1.0/24", "10.28.2.0/24", "10.28.3.0/24"]
azs                 = ["us-east-1a", "us-east-1b", "us-east-1c"]
IGW_name            = "Learning_IGW"
imagename           = "ami-0ecb62995f68bb549"
key_name            = "Tulasi"
env                 = "PROD"
instance_type       = "t2.micro"


---

## Prerequisites

Install the following tools:

- Terraform
- AWS CLI

Configure AWS credentials:

bash
aws configure


---

## Deployment Steps

### Initialize Terraform

bash
terraform init


---

### Validate Terraform Code

bash
terraform validate


---

### Review Execution Plan

bash
terraform plan


---

### Deploy Infrastructure

bash
terraform apply


Type *yes* when prompted.

---

### Destroy Infrastructure

To remove all resources:

bash
terraform destroy


---

## AWS Provider Configuration

hcl
provider "aws" {
  region = "us-east-1"
}


---

## Author

Created for learning *Terraform and AWS Infrastructure Automation*.