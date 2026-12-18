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
<img width="639" height="366" alt="image" src="https://github.com/user-attachments/assets/4d8d2895-6b46-46e2-bb9d-c77ba0a671ed" />
<img width="1144" height="321" alt="image" src="https://github.com/user-attachments/assets/6c93fc36-c354-4db5-a8d3-98a417a3e4c8" />
<img width="681" height="288" alt="image" src="https://github.com/user-attachments/assets/1fa3fb2c-ca57-4f74-bc8d-1167cd263d25" />
<img width="652" height="518" alt="image" src="https://github.com/user-attachments/assets/dabaa084-a169-4da7-96b8-05e5c7a46b37" />

    search AWS Organizations
    policies
    AWS Organizations/Policies/Service control policies/AdvancedModeRegionRestrictionSecurityControlPolicy
    If you already have AWS CLI configured, run:
        aws login
            AWS account	Account ID	Purpose
            New Project	6409-0638-2110	Recommended for our lab, if it is your personal sandbox
            Team Identity Delegated Admin	0216-8609-6777	Identity administration
            Team Management Account	3707-6710-4824	Organization management
            Step 1 — Select New Project
            New Project (6409-0638-2110)
        aws sts get-caller-identity
            {
            "UserId": "AROAZKOH7JMPF4XH2FF3D:34686428-e011-7041-eae5-c306e59ac875",
            "Account": "640906382110",
            "Arn": "arn:aws:sts::640906382110:assumed-role/AccountFullAccessRole/34686428-e011-7041-eae5-c306e59ac875"
            }
        aws configure set region us-east-1
        aws configure set output json
        EC2 policies : enable
    If you have IAM Identity Center configured, use:
        aws configure sso --profile aws-lab
    Then:
        aws sso login --profile aws-lab
        aws sts get-caller-identity --profile aws-lab
    
