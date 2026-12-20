# Step 3.1 — Understand the GitLab architecture
<img width="616" height="446" alt="image" src="https://github.com/user-attachments/assets/7becd859-79e3-49c8-aa4c-a63281c6bc92" />

# Step 3.2 — Create a GitLab group
    For someone starting from scratch:
    1. Sign in to GitLab.
    2. Select Create new → New group.
    3. Select Create group.
    4. Enter the following configuration.

<img width="636" height="143" alt="image" src="https://github.com/user-attachments/assets/f54d87e2-9b69-40af-b887-ed5ca39337f6" />

# Step 3.3 — Create the two GitLab projects
<img width="612" height="258" alt="image" src="https://github.com/user-attachments/assets/8dea533e-07ac-4772-b923-ce0bcef216e9" />

# Step 3.4 — Clone repositories locally
    New-Item -ItemType Directory -Path C:\DevOps\aws-platform-lab -Force
    cd C:\DevOps\aws-platform-lab
    git clone https://gitlab.com/aws-platform-lab/infra-modules.git
    git clone https://gitlab.com/aws-platform-lab/infra-live.git

# Step 3.5 — Understand the infra-modules repository
<img width="699" height="765" alt="image" src="https://github.com/user-attachments/assets/44dd1da8-d19a-4046-ae29-fe1a831e2ddc" />

# Step 3.6 — Understand the infra-live repository
<img width="555" height="816" alt="image" src="https://github.com/user-attachments/assets/9055bf7d-ced3-4597-8bc6-8036e29fc602" />

# Step 3.7 — Understand how the two repositories communicate
    This is one of the most important concepts in our entire lab.
    
    Inside infra-live/environments/dev/us-east-2/vpc/terragrunt.hcl, we reference our Terraform module:
    terraform {
      source = "git::https://gitlab.com/aws-platform-lab/infra-modules.git//modules/vpc?ref=v1.0.0"
    }

    Let's break down this line.
    git::https://gitlab.com/aws-platform-lab/infra-modules.git//modules/vpc?ref=v1.0.0
    
    git::
    Download the module using Git
    
    Repository URL
    Location of our Terraform code
    
    //modules/vpc
    Specific module directory
    
    ?ref=v1.0.0
    Specific module version

    When we execute terragrunt init, this is what happens:
<img width="556" height="447" alt="image" src="https://github.com/user-attachments/assets/24386b47-1937-419c-ae53-1f167751be23" />

# Step 3.8 — Why module versioning is important
<img width="569" height="386" alt="image" src="https://github.com/user-attachments/assets/5cd6897a-97fc-4285-9f23-31c4beff637e" />

# Step 3.9 — Understand GitLab repository authentication
<img width="563" height="727" alt="image" src="https://github.com/user-attachments/assets/98526fc8-a3e3-4162-a3f6-0eb19b9d0b21" />

# Step 3.10 — Understand our PowerShell automation
<img width="592" height="183" alt="image" src="https://github.com/user-attachments/assets/7e4adda8-3e7c-4f82-bf32-609497ba33dd" />

<img width="612" height="283" alt="image" src="https://github.com/user-attachments/assets/aea5373b-f25e-4a06-8797-8764e6262dc3" />

