# Step 1 — Create your GitLab account
# Step 2 — Create a GitLab group
    Enter the following information:
    Field              	            Value
    Group name	                    aws-platform-lab
    Group URL	                      aws-platform-lab
    Visibility level	              Private
    Who will be using this group?	  Just me
    Purpose	                        Learning GitLab
    Click Create group.

# Step 3 — Create two GitLab repositories
    Inside your new group, select New project → Create blank project.
<img width="663" height="226" alt="image" src="https://github.com/user-attachments/assets/8475af07-da2b-4b7d-aaa9-de1c41421954" />

# Step 4 — Install the required tools on Windows
        1-  Install Git
            winget install --id Git.Git -e
        2- Install AWS CLI
            winget install --id Amazon.AWSCLI -e
        3- Install Terraform
            winget install --id Hashicorp.Terraform -e
        4- Install Terragrunt
            winget search terragrunt
        5- Install Visual Studio Code
            winget install --id Microsoft.VisualStudioCode -e
        6- Verify all installations
            git --version
            aws --version
            terraform version
            terragrunt --version
            code --version

# Step 5 — Configure your local Git identity
    git config --global user.name "DuboisJou"
    git config --global user.email "tanekemgangdubois@gmail.com"
    git config --global init.defaultBranch main
    git config --global --list
    Use the same email address you registered with GitLab.
# Step 6 — Configure AWS authentication
<img width="630" height="398" alt="image" src="https://github.com/user-attachments/assets/099f7198-8696-42e2-9918-c712351bfe95" />
    If you already have AWS CLI configured, run:
        aws sts get-caller-identity
    If you have IAM Identity Center configured, use:
        aws configure sso --profile aws-lab
    Then:
        aws sso login --profile aws-lab
        aws sts get-caller-identity --profile aws-lab
    
