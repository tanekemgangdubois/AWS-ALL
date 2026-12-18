# GitLab repository setup

## Step 1 — Final AWS verification
  aws sts get-caller-identity
    {
    "UserId": "AROAZKOH7JMPF4XH2FF3D:34686428-e011-7041-eae5-c306e59ac875",
    "Account": "640906382110",
    "Arn": "arn:aws:sts::640906382110:assumed-role/AccountFullAccessRole/34686428-e011-7041-eae5-c306e59ac875"
    }
  aws configure set region us-east-2
  aws ec2 describe-vpcs --region us-east-2
    {
      "Vpcs": [
          {
              "OwnerId": "640906382110",
              "InstanceTenancy": "default",
              "CidrBlockAssociationSet": [
                  {
                      "AssociationId": "vpc-cidr-assoc-0419c483e34f8407a",
                      "CidrBlock": "172.31.0.0/16",
                      "CidrBlockState": {
                          "State": "associated"
                      }
                  }
              ],
              "IsDefault": true,
              "BlockPublicAccessStates": {
                  "InternetGatewayBlockMode": "off"
              },
              "VpcId": "vpc-0063c10313af36b39",
              "State": "available",
              "CidrBlock": "172.31.0.0/16",
              "DhcpOptionsId": "dopt-0e9b239d1e54d1180"
          }
      ]
  }
      telecharger terragrunt:
      Invoke-WebRequest `
      -Uri "https://github.com/gruntwork-io/terragrunt/releases/latest/download/terragrunt_windows_amd64.exe" `
      -OutFile "C:\terragrunt\terragrunt.exe"

      mkdir C:\DevOps\aws-platform-lab
      cd C:\DevOps\aws-platform-lab
      git clone https://gitlab.com/aws-platform-lab/infra-modules.git
      git clone https://gitlab.com/aws-platform-lab/infra-live.git

<img width="626" height="541" alt="image" src="https://github.com/user-attachments/assets/5fc4899b-8d12-4529-81dd-7977963ef08b" />
<img width="681" height="334" alt="image" src="https://github.com/user-attachments/assets/9a0498c7-9718-42c8-aeed-6e48b449403a" />

### Step 1 — Open your infra-modules repository
    cd C:\DevOps\aws-platform-lab\infra-modules
    git remote -v
    git branch --show-current

### Step 2 — Validate your VPC module
    cd modules/vpc
    terraform fmt -check
    terraform init -backend=false
    terraform validate

### Step 3 — Synchronize with GitLab
    cd ../..
    git status
    git pull --ff-only origin main
    git log -1 --oneline

### Step 4 — Create the Git tag
    git tag -a v1.0.0 -m "Initial release of AWS VPC module"

### Step 5 — Push the tag to GitLab
    git push origin v1.0.0

### Step 6 — Verify the tag
    git tag
    git ls-remote --tags origin v1.0.0

      cd C:\DevOps\aws-platform-lab\infra-live
      terragrunt hcl fmt
      git status
      git add .
      git commit -m "feat: configure Terragrunt DEV VPC"
      git push origin main

      cd environments/dev/us-east-2/vpc
      terragrunt init --backend-bootstrap #Create the S3 bucket using separate Terraform code
      aws s3 ls
      aws s3api get-bucket-versioning --bucket aws-platform-lab-tfstate-640906382110
      terragrunt plan
<img width="642" height="653" alt="image" src="https://github.com/user-attachments/assets/3ae3572c-986d-4caa-8714-aae37df654f4" />

### 4. Deploy the VPC
    C:\DevOps\aws-platform-lab\infra-live\environments\dev\us-east-2\vpc
    terragrunt plan -out vpc.tfplan
    terragrunt apply vpc.tfplan
    terragrunt output
    terragrunt state list
    
