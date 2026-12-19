---
title : "Các bước chuẩn bị"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### Mục tiêu

Chuẩn bị tài khoản IAM với đúng quyền triển khai, cài đặt đầy đủ công cụ dòng lệnh trên Windows PowerShell, tạo AWS CLI profile tên **`agripulse`** tại Region `ap-southeast-1`, clone mã nguồn 4 nhánh và khởi tạo hàm trợ giúp đọc CloudFormation Outputs.

#### 1. Tạo và gắn IAM Policy triển khai Workshop

1. Đăng nhập AWS Console và mở [IAM Console](https://us-east-1.console.aws.amazon.com/iam/home#/policies).
2. Ở thanh điều hướng bên trái, chọn **Policies** → nhấn **Create policy**.
3. Chuyển sang tab **JSON**, xóa nội dung mặc định và dán policy sau vào trình soạn thảo:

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

**Kết quả mong đợi:** Trình soạn thảo JSON hiển thị đủ quyền của `AgriPulseWorkshopDeployAndManage` và không báo lỗi cú pháp.

![IAM Policy JSON Editor](/images/5-Workshop/5.2-Prerequisite/iam-policy.png)

4. Nhấn **Next**, đặt **Policy name** là `AgriPulseWorkshopPolicy`, sau đó nhấn **Create policy**.
5. Vào **Users** (hoặc **User groups**) → chọn tài khoản IAM của bạn → tab **Permissions** → **Add permissions** → **Attach policies directly** → tích chọn `AgriPulseWorkshopPolicy` → **Next** → **Add permissions**.

{{% notice warning %}}
Policy trên chỉ dùng cho người vận hành khi triển khai 4 stack SAM trong lab. Ở phía tài nguyên AWS, mỗi Lambda execution role do SAM tạo ra đều tuân thủ nguyên tắc **least privilege** (chỉ đọc/ghi đúng bảng DynamoDB, hàng đợi SQS và SES identity được chỉ định). Không lưu AWS Access Key hay Secret Key vào GitHub.
{{% /notice %}}

#### 2. Cài đặt công cụ trên Windows

Cài đặt đầy đủ các công cụ sau trước khi bắt đầu:

+ **Git:** [git-scm.com/download/win](https://git-scm.com/download/win)
+ **Python 3.12 (bắt buộc đúng phiên bản runtime của 4 Lambda):** [python.org/downloads](https://www.python.org/downloads/)
+ **AWS CLI v2 (Windows MSI):** [AWSCLIV2.msi](https://awscli.amazonaws.com/AWSCLIV2.msi)
+ **AWS SAM CLI (Windows MSI):** [AWS_SAM_CLI_64_PY3.msi](https://github.com/aws/aws-sam-cli/releases/latest/download/AWS_SAM_CLI_64_PY3.msi)
+ **Node.js 20 LTS & npm:** [nodejs.org](https://nodejs.org/)

Mở **Windows PowerShell** và chạy lệnh kiểm tra:

```powershell
git --version
py -3.12 --version
aws --version
sam --version
node --version
npm --version
```

**Kết quả mong đợi:** Cả 6 lệnh đều trả về phiên bản hợp lệ (trong đó `py -3.12` hiển thị `Python 3.12.x`).

{{% notice note %}}
Nếu PowerShell báo lỗi `running scripts is disabled on this system` khi kích hoạt `.venv`, chạy một lần lệnh sau rồi mở lại PowerShell:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
{{% /notice %}}

#### 3. Tạo AWS Profile tên `agripulse` tại Region `ap-southeast-1`

{{% notice info %}}
Các script kiểm tra của TV1 (`check_weather_aws.py`, `check_backfill.py`, `check_prices.py`, `upload_price_csv.py`) mặc định gọi `boto3.Session(profile_name="agripulse")`. Vì vậy hãy đặt tên profile chính xác là **`agripulse`** để toàn bộ workshop chạy thông suốt.
{{% /notice %}}

Chọn **một trong ba cách** sau tùy loại xác thực tài khoản AWS của bạn:

+ **Cách 1 — Đăng nhập Console qua trình duyệt (`aws login`, AWS CLI ≥ 2.32):**
```powershell
aws login --profile agripulse
```
+ **Cách 2 — Dùng AWS IAM Identity Center (SSO):**
```powershell
aws configure sso --profile agripulse
aws sso login --profile agripulse
```
+ **Cách 3 — Dùng Access Key của IAM User:**
```powershell
aws configure --profile agripulse
# Nhập Access Key ID, Secret Access Key, Default region: ap-southeast-1, Default output: json
```

Thiết lập biến môi trường cho phiên PowerShell hiện tại và xác minh danh tính:

```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
aws sts get-caller-identity --profile agripulse
```

**Kết quả mong đợi:** Terminal trả về JSON chứa `UserId`, `Account` và `Arn` thuộc đúng tài khoản lab của bạn.

![AWS Caller Identity](/images/5-Workshop/5.2-Prerequisite/aws-sso-identity.png)

#### 4. Clone mã nguồn 4 nhánh và chuẩn bị hàm đọc Outputs

1. Clone độc lập 4 nhánh thành viên từ [TrieuHieu842/AWS-AgriPulse](https://github.com/TrieuHieu842/AWS-AgriPulse):

```powershell
New-Item -ItemType Directory -Force -Path D:\AWS\AgriPulse-team | Out-Null
cd D:\AWS\AgriPulse-team

git clone --branch feature/tv1-data-collection --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git tv1-data-collection
git clone --branch feature/tv2-analytics --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git tv2-analytics
git clone --branch feature/tv3-web-api --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git tv3-web-api
git clone --branch codex/tv4-notification --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git tv4-notification
```

2. Tạo môi trường ảo Python 3.12 mẫu cho phân hệ đầu tiên (`data-collection`):

```powershell
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pip install "botocore[crt]"
```

{{% notice note %}}
Gói `botocore[crt]` là **bắt buộc** nếu bạn đăng nhập bằng `aws login` (AWS CLI ≥ 2.32); nếu thiếu, các script Python (`check_weather_aws.py`, `lab.py`) sẽ báo `MissingDependencyException`.
{{% /notice %}}

3. Định nghĩa hàm trợ giúp PowerShell `Get-StackOutput` dùng xuyên suốt các bước triển khai để lấy ARN/tên tài nguyên tự động thay cho việc copy thủ công:

```powershell
function Get-StackOutput($Stack, $Key) {
    aws cloudformation describe-stacks --stack-name $Stack --region ap-southeast-1 --profile agripulse --query "Stacks[0].Outputs[?OutputKey=='$Key'].OutputValue" --output text
}
```

{{% notice tip %}}
Toàn bộ dịch vụ dùng trong workshop (DynamoDB On-Demand, Lambda, SQS, HTTP API, CloudFront `PriceClass_200`) chỉ tính phí theo lưu lượng rất thấp, và ở Bước 5.6 bạn có thể bật `CreateAccountBudget=true` để đặt ngưỡng cảnh báo **10 USD/tháng**. Nhớ chạy **Bước 5.8 – Dọn dẹp tài nguyên** khi hoàn thành.
{{% /notice %}}
