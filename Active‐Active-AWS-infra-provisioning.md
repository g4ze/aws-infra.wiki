

# AWS-Infra Wiki

## Overview
The `aws-infra` repository is a Terraform-based solution for managing AWS infrastructure. It provides modular configurations for deploying and maintaining cloud resources effectively, adhering to Infrastructure as Code (IaC) principles.

---

## 1. Modules and Components

### Network
![image](https://github.com/user-attachments/assets/366f43eb-f307-459e-9207-9fd3a774e951)


[here](https://github.com/g4ze/aws-infra/blob/78b3d940c10711db2e28f716b141659ba20adb7b/modules/network) as you can see the network module itself uses several other modules and resiurces to encapsulate everything required into one single partent module. This helps us keeping the code concise and organised, in my opinion.
It contains Nat and VPC sub modules.

### ELB
![image](https://github.com/user-attachments/assets/d9ca48c5-9ff3-42b4-bc22-d42efa1d2869)

[here](https://github.com/g4ze/aws-infra/blob/65544a12d72f2c08cbf5844427b825e1fa4e846b/modules/elb) here is the elb odule which is responsible for managing the load-balancing, target-groups and listeners.

### Servers
![image](https://github.com/user-attachments/assets/60cfbd7c-776b-41ac-b1b9-2694dd7c28df)

[here](https://github.com/g4ze/aws-infra/blob/78b3d940c10711db2e28f716b141659ba20adb7b/modules/server) the folder is responsible for spinning up servers in the required availability zones. It also setups the bastion host for secure ssh!



### `main.tf`
This file defines the core AWS resources managed by Terraform. Key resources include:
- **VPC (Virtual Private Cloud):** Provides network isolation for your resources.
- **Subnets:** Logical divisions within the VPC.
- **EC2 Instances:** Compute resources for running applications.
- **Security Groups:** Firewall rules for resource communication.
- Additional components may include RDS, S3, or Lambda.

### `provider.tf`
Specifies the AWS provider configuration:
- AWS region: `us-east-1` (default).
- Authentication: Uses access keys or profiles.

### `variables.tf`
Defines the input variables for Terraform configurations. Examples include:
- `region`: AWS region to deploy resources.
- `instance_type`: Type of EC2 instance (e.g., `t2.micro`).
- `vpc_cidr`: CIDR block for the VPC.

### `outputs.tf`
Defines outputs for important resource details, such as:
- Public IP of EC2 instances.
- VPC ID and Subnet IDs.

### `terraform.tfvars`
Contains default values for variables, making it easier to customize deployments. For example:
- `region = "us-east-1"`
- `instance_type = "t2.micro"`

### `versions.tf`
Specifies Terraform version and required provider versions to ensure consistency.

---

## 2. Prerequisites

### System Requirements
- **Terraform**: v1.0+
- **AWS CLI**: v2+
- **Credentials**: Set up your AWS credentials using `aws configure`.

### AWS Setup
Ensure your IAM role has sufficient permissions, including:
- `ec2:*`
- `vpc:*`
- `s3:*`
etc

---

## 3. Getting Started

### Clone the Repository
```bash
git clone https://github.com/g4ze/aws-infra.git
cd aws-infra
```

### Initialize Terraform
```bash
terraform init
```

### Apply Configuration
```bash
terraform apply
```

### Destroy Resources
To delete all resources:
```bash
terraform destroy
```

---

## 4. Features
- Modular and customizable configurations.
- Supports multi-region and multi-environment setups.
- Automated provisioning and resource scaling.

---

## 5. Contributing
- Fork the repository.
- Create a feature branch.
- Submit a pull request.

---

## 6. License
This project is licensed under the MIT License.

---