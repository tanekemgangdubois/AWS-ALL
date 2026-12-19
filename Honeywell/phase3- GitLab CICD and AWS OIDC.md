<img width="653" height="664" alt="image" src="https://github.com/user-attachments/assets/d8af4307-d838-4200-95b0-675b7b821fcb" />
<img width="699" height="683" alt="image" src="https://github.com/user-attachments/assets/f2b006c4-1e8f-44a6-b793-de0736b4ce9e" />


# 4. Start AWS OIDC configuration
    aws sts get-caller-identity
    {                                                                                                   
    "UserId": "AROAZKOH7JMPF4XH2FF3D:34686428-e011-7041-eae5-c306e59ac875",
    "Account": "640906382110",
    "Arn": "arn:aws:sts::640906382110:assumed-role/AccountFullAccessRole/34686428-e011-7041-eae5-c306e59ac875"
    }

    aws iam list-open-id-connect-providers
    {                                                                                                   
    "OpenIDConnectProviderList": []
    }

    
### Create the AWS OIDC provider
    
    1. Open the AWS IAM Identity Providers Console.
    2. Confirm that you are in AWS account 640906382110.
    3. Click Add provider.
    4. Select OpenID Connect.
    5. Enter the following configuration:
    https://gitlab.com
    sts.amazonaws.com
    add

    verifier:
    aws iam list-open-id-connect-providers
<img width="645" height="516" alt="image" src="https://github.com/user-attachments/assets/6a502991-5a5a-4a74-9dcc-79304ab02f3b" />

### We can now create the IAM role that GitLab will use to authenticate with AWS.
    Go to the AWS IAM Roles Console.
    - Click Create role.
    - Under Trusted entity type, select Custom trust policy.
    - Remove the existing JSON.
    - Paste the following trust policy.

    {
          "Version": "2012-10-17",
          "Statement": [
              {
                  "Effect": "Allow",
                  "Principal": {
                      "Federated": "arn:aws:iam::640906382110:oidc-provider/gitlab.com"
                  },
                  "Action": "sts:AssumeRoleWithWebIdentity",
                  "Condition": {
                      "StringEquals": {
                          "gitlab.com:aud": "sts.amazonaws.com",
                          "gitlab.com:sub": "project_path:aws-platform-lab/infra-live:ref_type:branch:ref:main"
                      }
                  }
              }
          ]
      }

      next
      next
      role name: gitlab-terragrunt-dev-role
      description: Allows GitLab CI/CD to deploy DEV AWS infrastructure using Terragrunt and OIDC authentication.
<img width="654" height="582" alt="image" src="https://github.com/user-attachments/assets/9858a58f-5604-4b41-a98f-892d11b53c38" />

      verify the iam role
      aws iam get-role --role-name gitlab-terragrunt-dev-role

### 2. Create the IAM permission policy
      Open the AWS IAM Policies Console.
      Click Create policy, select the JSON editor, remove the existing content, and paste the following policy.
      {
        "Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "TerraformStateBucketAccess",
            "Effect": "Allow",
            "Action": [
              "s3:ListBucket",
              "s3:GetBucketLocation",
              "s3:GetBucketVersioning",
              "s3:GetEncryptionConfiguration"
            ],
            "Resource": "arn:aws:s3:::aws-platform-lab-tfstate-640906382110"
          },
          {
            "Sid": "TerraformStateAccess",
            "Effect": "Allow",
            "Action": [
              "s3:GetObject",
              "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::aws-platform-lab-tfstate-640906382110/environments/dev/us-east-2/vpc/terraform.tfstate"
          },
          {
            "Sid": "TerraformStateLockAccess",
            "Effect": "Allow",
            "Action": [
              "s3:GetObject",
              "s3:PutObject",
              "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::aws-platform-lab-tfstate-640906382110/environments/dev/us-east-2/vpc/terraform.tfstate.tflock"
          },
          {
            "Sid": "ReadNetworkResources",
            "Effect": "Allow",
            "Action": [
              "ec2:Describe*"
            ],
            "Resource": "*",
            "Condition": {
              "StringEquals": {
                "aws:RequestedRegion": "us-east-2"
              }
            }
          },
          {
            "Sid": "ManageNetworkResources",
            "Effect": "Allow",
            "Action": [
              "ec2:CreateVpc",
              "ec2:DeleteVpc",
              "ec2:ModifyVpcAttribute",
              "ec2:CreateSubnet",
              "ec2:DeleteSubnet",
              "ec2:ModifySubnetAttribute",
              "ec2:CreateInternetGateway",
              "ec2:DeleteInternetGateway",
              "ec2:AttachInternetGateway",
              "ec2:DetachInternetGateway",
              "ec2:CreateRouteTable",
              "ec2:DeleteRouteTable",
              "ec2:CreateRoute",
              "ec2:DeleteRoute",
              "ec2:ReplaceRoute",
              "ec2:AssociateRouteTable",
              "ec2:DisassociateRouteTable",
              "ec2:ReplaceRouteTableAssociation",
              "ec2:CreateTags",
              "ec2:DeleteTags"
            ],
            "Resource": "*",
            "Condition": {
              "StringEquals": {
                "aws:RequestedRegion": "us-east-2"
              }
            }
          }
        ]
      }

      next
      gitlab-terragrunt-dev-policy
      Allows GitLab CI/CD to manage AWS VPC infrastructure and Terraform remote state for the DEV environment.
      Click Create policy.

### Attach the policy to the role
    Open AWS IAM Roles.
    1. Select gitlab-terragrunt-dev-role.
    2. Click Add permissions.
    3. Select Attach policies.
    4. Search for gitlab-terragrunt-dev-policy.
    5. Select the policy and click Add permissions.
      
<img width="642" height="548" alt="image" src="https://github.com/user-attachments/assets/7ad4995b-b308-4977-aab9-68f53f1f8c00" />

### 6. Verify the attached policy
      aws iam list-attached-role-policies --role-name gitlab-terragrunt-dev-role

### Configure GitLab variables
        Open your infra-live repository
        Navigate to Settings → CI/CD → Variables → Expand → Add variable.
        Key	                Value
        AWS_ROLE_ARN	    arn:aws:iam::640906382110:role/gitlab-terragrunt-dev-role
        AWS_DEFAULT_REGION	us-east-2
        AWS_ACCOUNT_ID	    640906382110
<img width="710" height="327" alt="image" src="https://github.com/user-attachments/assets/519717d2-ed9d-495b-ad9d-8c815d6d907e" />

### Allow access to the private module repository
        Open your infra-modules repository.
        Navigate to:
        Settings → CI/CD → Job token permissions → CI/CD job token allowlist → Add
        Add this project: aws-platform-lab/infra-live
        Select the project and save.
        This allows authorized GitLab jobs to download our private Terraform modules using CI_JOB_TOKEN.
<img width="796" height="534" alt="image" src="https://github.com/user-attachments/assets/3a238f7f-bff7-4b07-b8d4-ce2305ceb19f" />

        vpc
        terragrunt plan
        Plan: 13 to add, 0 to change, 0 to destroy.

### GitLab configuration
<img width="775" height="287" alt="image" src="https://github.com/user-attachments/assets/4c2d479b-3133-4971-b403-cabad11b48c8" />
<img width="806" height="469" alt="image" src="https://github.com/user-attachments/assets/1de7df86-890c-4ffd-a3c9-fef88a491ced" />
<img width="806" height="603" alt="image" src="https://github.com/user-attachments/assets/aba4d87b-9de2-47a0-afd2-0754aacb92e2" />

        :\DevOps\aws-platform-lab\infra-live>
        Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
        .\scripts\init-gitlab-pipeline.ps1 -Force
        git add .gitlab-ci.yml .gitlab scripts
        git status
        git commit -m "Implement modular Terragrunt GitLab CI/CD pipeline"
        git push origin main

<img width="793" height="613" alt="image" src="https://github.com/user-attachments/assets/1cee82e4-c274-4ffd-b021-8875ae82b44e" />
