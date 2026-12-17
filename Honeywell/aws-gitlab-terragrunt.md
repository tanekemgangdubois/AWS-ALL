# 1. Understand the technology stack
        Technology	Responsibility
        AWS	Cloud infrastructure
        Terraform	Reusable infrastructure modules
        Terragrunt	Terraform orchestration, configuration reuse and dependency management
        GitLab	Source code repositories
        GitLab CI/CD	Automated validation, plan and deployment
        GitLab Runner	Executes pipeline jobs
        AWS IAM + OIDC	Secure pipeline authentication
        Amazon S3	Remote Terraform state
        AWS KMS	Encryption
        
# 2. Target architecture
<img width="622" height="701" alt="image" src="https://github.com/user-attachments/assets/6c33541d-98b1-4d7d-afc8-ea7f29cfb6cc" />


# 3. Our implementation roadmap
    We will build everything progressively rather than deploy all the AWS resources at once.
    Phase	Implementation
    1	AWS account, GitLab and local tools
    2	GitLab repository structure
    3	AWS IAM and GitLab OIDC authentication
    4	S3 remote state and locking
    5	Terraform VPC module
    6	Terragrunt root and environment configurations
    7	GitLab Validate, Plan, Apply and Destroy pipelines
    8	Public and private subnets, route tables and security groups
    9	EC2 and IAM modules
    10	EKS, ECR and application infrastructure
    11	Dev, Test and Prod environments
    12	Security scanning, approvals and enterprise best practices

# 4. GitLab repository structure
        We will create a GitLab group named aws-platform containing two repositories.
         aws-platform
         infra-modules
        Reusable Terraform modules infra-live
        Terragrunt configurations and deployment pipelines
## Repository 1: infra-modules
        infra-modules/
        ├── modules/
        │   ├── vpc/
        │   │   ├── main.tf
        │   │   ├── variables.tf
        │   │   ├── outputs.tf
        │   │   └── versions.tf
        │   ├── ec2/
        │   ├── iam/
        │   ├── s3/
        │   ├── security-group/
        │   ├── eks/
        │   └── ecr/
        ├── .gitlab-ci.yml
        └── README.md

## Repository 2: infra-live
        infra-live/
        ├── root.hcl
        ├── environments/
        │   ├── dev/
        │   │   ├── env.hcl
        │   │   └── us-east-1/
        │   │       ├── region.hcl
        │   │       ├── vpc/
        │   │       │   └── terragrunt.hcl
        │   │       ├── ec2/
        │   │       │   └── terragrunt.hcl
        │   │       └── eks/
        │   │           └── terragrunt.hcl
        │   ├── test/
        │   └── prod/
        ├── bootstrap/
        ├── .gitlab-ci.yml
        ├── .gitignore
        └── README.md
        The advantage is that we write our Terraform modules once and reuse them across multiple environments.

# 5. How Terragrunt uses Terraform modules
        For example, our DEV VPC configuration will look like this.
        
        File: environments/dev/us-east-1/vpc/terragrunt.hcl
