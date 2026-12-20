# Step 2.1 — Understand AWS Organizations
    AWS Organizations allows a company to centrally manage multiple AWS accounts, permissions, security policies and billing.
<img width="662" height="428" alt="image" src="https://github.com/user-attachments/assets/c762ccce-3714-40a9-bc8c-43738d34619a" />

# Step 2.2 — Understand Azure vs. AWS
<img width="632" height="368" alt="image" src="https://github.com/user-attachments/assets/094a101d-f624-4204-8ef6-3f020cfdecac" />

# Step 2.3 — Authenticate to AWS locally
    aws login
    Select your workload account, New Project,
    aws sts get-caller-identity

    Expected structure:
    {
    "UserId": "...",
    "Account": "YOUR_AWS_ACCOUNT_ID",
    "Arn": "arn:aws:sts::YOUR_AWS_ACCOUNT_ID:assumed-role/..."
    }

    This command tells us:
    - Which AWS account we are connected to.
    - Which IAM identity we are using.
    - Whether AWS authentication is working.

# Step 2.4 — Understand AWS IAM
<img width="729" height="625" alt="image" src="https://github.com/user-attachments/assets/0bcb5c8d-2f62-4da7-928e-e73fa1534e14" />

# Step 2.5 — Understand SCP restrictions
<img width="659" height="338" alt="image" src="https://github.com/user-attachments/assets/20aa7f65-f5eb-469a-893b-c52e3b8251c2" />

# Step 2.6 — Verify AWS regions
<img width="681" height="607" alt="image" src="https://github.com/user-attachments/assets/c5d068ab-0fb4-48bf-ab3a-1d68c4ca254f" />

# Step 2.7 — Configure the default region
    aws configure set region us-east-2
    Verify:
    aws configure list

# Step 2.8 — Review our target network
<img width="586" height="752" alt="image" src="https://github.com/user-attachments/assets/1f8a8161-eae7-4feb-bdc2-a021442f658e" />

# Phase 2 — Verification checklist
    Phase 2 progress
    
    [ ] AWS CLI authentication verified
    [ ] Correct AWS account verified
    [ ] IAM concepts understood
    [ ] SCP restrictions understood
    [ ] us-east-2 region verified
    [ ] Availability zones verified
    [ ] Default region configured
    [ ] Target VPC architecture understood
