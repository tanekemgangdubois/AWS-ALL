# Step 1.1 — Understand our tools
    Tool	Purpose
    AWS CLI	Communicate with AWS
    Terraform	Create and manage infrastructure
    Terragrunt	Orchestrate and configure Terraform
    Git	Source code version control
    GitLab	Host repositories and execute pipelines
    VS Code	Develop and manage infrastructure code
    PowerShell	Automate local tasks

# Step 1.2 — Terraform vs. Terragrunt
    Terraform defines what infrastructure we want to create.
    
    For example, creating a VPC:
    
    resource "aws_vpc" "this" {
      cidr_block = var.vpc_cidr
    
      tags = {
        Name = var.vpc_name
      }
    }


    Terragrunt determines which Terraform module to use and which configuration to pass to it.
    terraform {
      source = "git::https://gitlab.com/aws-platform-lab/infra-modules.git//modules/vpc?ref=v1.0.0"
    }
    
    inputs = {
      vpc_name = "vpc-dev"
      vpc_cidr = "10.10.0.0/16"
    }

<img width="652" height="415" alt="image" src="https://github.com/user-attachments/assets/f27d5915-5431-4105-acf1-4f6bc04293db" />

# Step 1.3 — Verify installed tools
    Open VS Code and run the following commands in PowerShell:
    aws --version
    terraform --version
    terragrunt --version
    git --version
    code --version

# Step 1.4 — Verify executable locations
    where.exe aws
    where.exe terraform
    where.exe terragrunt
    where.exe git
    
    This helps us verify that Windows can locate each executable through the PATH environment variable.

# Step 1.5 — Verify our workspace
    cd C:\DevOps\aws-platform-lab
    Get-ChildItem
    
    Our existing workspace should look like this:
     C:\DevOps\aws-platform-lab
         infra-modules
         infra-live
