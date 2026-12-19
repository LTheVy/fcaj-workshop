---
title : "Prerequisites"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### Objective

Configure an IAM identity with deployment permissions, install local CLI tools on Windows PowerShell, set up an AWS CLI profile named **`agripulse`** in `ap-southeast-1`, clone all 4 member branches, and load a helper function for CloudFormation outputs.

#### 1. Create and Attach the Workshop IAM Policy

1. Sign in to the AWS Console and open the [IAM Console](https://us-east-1.console.aws.amazon.com/iam/home#/policies).
2. In the left navigation pane, choose **Policies** → **Create policy**.
3. Switch to the **JSON** tab, replace the default template, and paste:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AgriPulseWorkshopDeployAndManage",
            "Effect": "Allow",
            "Action": [
                "apigateway:*",
                "budgets:*",
                "cloudformation:*",
                "cloudfront:*",
                "cloudwatch:*",
                "dynamodb:*",
                "iam:AttachRolePolicy",
                "iam:CreateRole",
                "iam:DeleteRole",
                "iam:DeleteRolePolicy",
                "iam:DetachRolePolicy",
                "iam:GetRole",
                "iam:GetRolePolicy",
                "iam:ListRolePolicies",
                "iam:PassRole",
                "iam:PutRolePolicy",
                "iam:TagRole",
                "lambda:*",
                "logs:*",
                "s3:*",
                "scheduler:*",
                "ses:*",
                "sns:*",
                "sqs:*",
                "sts:GetCallerIdentity"
            ],
            "Resource": "*"
        }
    ]
}
```

**Expected result:** The JSON editor displays `AgriPulseWorkshopDeployAndManage` with zero syntax errors.

![IAM Policy JSON Editor](/images/5-Workshop/5.2-Prerequisite/iam-policy.png)

4. Click **Next**, set **Policy name** to `AgriPulseWorkshopPolicy`, and click **Create policy**.
5. Open **Users** (or **User groups**) → select your IAM user → **Permissions** tab → **Add permissions** → **Attach policies directly** → check `AgriPulseWorkshopPolicy` → **Next** → **Add permissions**.

{{% notice warning %}}
This broad policy is strictly for the operator deploying the 4 SAM stacks in a lab environment. Inside AWS, each SAM-generated Lambda execution role follows **least privilege** (scoped to specific DynamoDB tables, SQS queues, and SES identities). Never commit AWS Access Keys or Secret Keys to GitHub.
{{% /notice %}}

#### 2. Install Local Windows Tools

Install the following tools before continuing:

+ **Git:** [git-scm.com/download/win](https://git-scm.com/download/win)
+ **Python 3.12 (exact runtime used by all 4 Lambda functions):** [python.org/downloads](https://www.python.org/downloads/)
+ **AWS CLI v2 (Windows MSI):** [AWSCLIV2.msi](https://awscli.amazonaws.com/AWSCLIV2.msi)
+ **AWS SAM CLI (Windows MSI):** [AWS_SAM_CLI_64_PY3.msi](https://github.com/aws/aws-sam-cli/releases/latest/download/AWS_SAM_CLI_64_PY3.msi)
+ **Node.js 20 LTS & npm:** [nodejs.org](https://nodejs.org/)

Open **Windows PowerShell** and verify all versions:

```powershell
git --version
py -3.12 --version
aws --version
sam --version
node --version
npm --version
```

**Expected result:** Every command prints a valid version (with `py -3.12` returning `Python 3.12.x`).

{{% notice note %}}
If PowerShell throws `running scripts is disabled on this system` when activating `.venv`, run once and reopen PowerShell:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
{{% /notice %}}

#### 3. Configure the `agripulse` AWS Profile in `ap-southeast-1`

{{% notice info %}}
TV1 helper scripts (`check_weather_aws.py`, `check_backfill.py`, `check_prices.py`, `upload_price_csv.py`) hardcode `boto3.Session(profile_name="agripulse")`. Naming your CLI profile **`agripulse`** avoids editing any script.
{{% /notice %}}

Pick **one of three authentication methods** matching your AWS account setup:

+ **Option 1 — Browser-based login (`aws login`, AWS CLI ≥ 2.32):**
```powershell
aws login --profile agripulse
```
+ **Option 2 — AWS IAM Identity Center (SSO):**
```powershell
aws configure sso --profile agripulse
aws sso login --profile agripulse
```
+ **Option 3 — IAM User Access Keys:**
```powershell
aws configure --profile agripulse
# Enter Access Key ID, Secret Access Key, Default region: ap-southeast-1, Default output: json
```

Set session environment variables and verify caller identity:

```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
aws sts get-caller-identity --profile agripulse
```

**Expected result:** The terminal outputs JSON with `UserId`, `Account`, and `Arn` for your lab account.

![AWS Caller Identity](/images/5-Workshop/5.2-Prerequisite/aws-sso-identity.png)

#### 4. Clone the 4 Branches and Define the Output Helper

1. Clone all 4 member branches from [TrieuHieu842/AWS-AgriPulse](https://github.com/TrieuHieu842/AWS-AgriPulse):

```powershell
New-Item -ItemType Directory -Force -Path D:\AWS\AgriPulse-team | Out-Null
cd D:\AWS\AgriPulse-team

git clone --branch feature/tv1-data-collection --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git tv1-data-collection
git clone --branch feature/tv2-analytics --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git tv2-analytics
git clone --branch feature/tv3-web-api --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git tv3-web-api
git clone --branch codex/tv4-notification --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git tv4-notification
```

2. Create the Python 3.12 virtual environment for the first module (`data-collection`):

```powershell
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pip install "botocore[crt]"
```

{{% notice note %}}
Installing `botocore[crt]` is **required** if you sign in via `aws login` (AWS CLI ≥ 2.32); otherwise Python scripts (`check_weather_aws.py`, `lab.py`) raise `MissingDependencyException`.
{{% /notice %}}

3. Define a `Get-StackOutput` PowerShell helper used across subsequent steps so resource ARNs and names flow automatically between stacks:

```powershell
function Get-StackOutput($Stack, $Key) {
    aws cloudformation describe-stacks --stack-name $Stack --region ap-southeast-1 --profile agripulse --query "Stacks[0].Outputs[?OutputKey=='$Key'].OutputValue" --output text
}
```

{{% notice tip %}}
All AWS services used here (DynamoDB On-Demand, Lambda, SQS, HTTP API, CloudFront `PriceClass_200`) stay within minimal pay-per-use cost, and in Section 5.6 you can enable `CreateAccountBudget=true` for a **10 USD/month** budget alert. Always run **Section 5.8 – Clean up** when done.
{{% /notice %}}
