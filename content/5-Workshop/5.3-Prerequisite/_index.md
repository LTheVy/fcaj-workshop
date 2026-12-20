---
title: "Prerequisites"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Before deploying AgriPulse, you need to set up an AWS account, development tools, source code, and the required configurations to deploy the system with AWS SAM.

This section is based on the integration/agripulse branch.

### 5.3.1. AWS Account, Region, and IAM

#### AWS Account and Region

You need an active AWS account with permissions to use the services required by the AgriPulse architecture.

| Parameter | Configuration |
| --- | --- |
| AWS Region | Asia Pacific (Singapore) |
| Region Code | ap-southeast-1 |
| Development Environment | dev |
| Integration Environment | int |
| Business Timezone | Asia/Ho_Chi_Minh |
| Infrastructure as Code | AWS SAM, AWS CloudFormation |

Open the [AWS Management Console](https://console.aws.amazon.com/) and select the Asia Pacific (Singapore) Region.

<!-- TODO: Add a screenshot of selecting the Asia Pacific (Singapore) Region in the AWS Console here -->

#### IAM Permissions

The deployment account should have permissions matching the scope of this workshop.

| Permission Group | Purpose |
| --- | --- |
| CloudFormation | Deploy and manage stacks. |
| IAM | Manage execution roles, policies, and PassRole within the required scope. |
| Lambda, EventBridge Scheduler | Deploy processing functions and scheduled rules. |
| DynamoDB, SQS | Manage data tables and event queues. |
| API Gateway, S3, CloudFront | Deploy the API and web frontend. |
| SES | Configure and send emails. |
| CloudWatch | Manage Logs, Metrics, and Alarms. |
| SNS, AWS Budgets | Configure alerts and budget tracking if used. |

We recommend using temporary credentials through IAM Identity Center, enabling MFA, and following the Least Privilege principle. Do not use the Root User for regular deployment tasks.

### 5.3.2. Install Required Tools

The tools below are used to prepare the source code, run tests, and deploy AgriPulse.

| Tool | Purpose | Download |
| --- | --- | --- |
| AWS CLI v2 | Interact with AWS from the command line. | [AWS CLI](https://aws.amazon.com/cli/) |
| AWS SAM CLI | Validate, build, and deploy serverless infrastructure. | [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) |
| Python 3.12 | Runtime for the four Lambda functions and backend test environment. | [Python](https://www.python.org/downloads/) |
| Git | Clone and manage source code versions. | [Git](https://git-scm.com/downloads) |
| Node.js and npm | Install dependencies and build the React/Vite frontend. | [Node.js](https://nodejs.org/) |
| Visual Studio Code | Read and edit source code (optional). | [VS Code](https://code.visualstudio.com/) |

#### Verify Tool Versions

After installing the tools, open PowerShell and run:

```powershell
aws --version
sam --version
py -3.12 --version
git --version
node --version
npm --version
```

Expected result: Every command prints its version number without any missing tool errors.

Python 3.12 is specified in the SAM templates. Your Node.js version should be compatible with the frontend project dependencies.

<!-- TODO: Add a screenshot of tool version checks in PowerShell (Figure 5.2) here -->

### 5.3.3. Obtain the Source Code

The AgriPulse source code is hosted on GitHub. This workshop uses the integration branch that includes all four subsystems.

* Repository: [AWS-AgriPulse](https://github.com/TrieuHieu842/AWS-AgriPulse)
* Branch: [integration/agripulse](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)

Clone the repository:

```powershell
git clone --branch integration/agripulse --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git
cd AWS-AgriPulse
```

Check the current branch and commit:

```powershell
git branch --show-current
git rev-parse HEAD
```

Expected output for the first command:

```text
integration/agripulse
```

The second command prints the current commit hash so you can record the exact code version used in the workshop.

#### Folder Structure

```text
AWS-AgriPulse/
|-- data-collection/      (TV1 - Data collection and storage)
|-- analytics/            (TV2 - Data analysis and event generation)
|-- web-api/              (TV3 - Backend API and frontend)
|-- notification/         (TV4 - Notifications and operations)
|-- .gitignore
```

#### Main Infrastructure Files

| Subsystem | AWS SAM Template |
| --- | --- |
| Data Collection & Storage | data-collection/template.yaml |
| Analytics | analytics/template.yaml |
| Web & API | web-api/infrastructure/template.yaml |
| Notification | notification/template.yaml |

<!-- TODO: Add a screenshot of the repository structure on the integration/agripulse branch (Figure 5.3) here -->

### 5.3.4. Configure Environment Parameters

#### Step 1. Configure AWS Profile

If your account is managed through IAM Identity Center, run:

```powershell
aws configure sso --profile agripulse
```

Sign in to AWS:

```powershell
aws sso login --profile agripulse
```

These commands use IAM Identity Center to issue temporary credentials for the AWS CLI.

Set the profile and Region for your current session:

```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
```

Verify your active identity:

```powershell
aws sts get-caller-identity
```

Expected result: The AWS CLI returns your account ID and active IAM identity details.

![AWS CLI caller identity output](/images/5-Workshop/5.2-Prerequisite/aws-sso-identity.png "AWS CLI caller identity output (Figure 5.4)")

#### Step 2. Prepare DEV and INT Parameters

Each subsystem uses its own deployment parameters to separate the development and integration environments.

| Subsystem | Main Parameter | Purpose |
| --- | --- | --- |
| TV1 | Environment | Specify the target environment. |
| TV1 | EnableWeatherSchedules | Enable or disable weather collection schedules. |
| TV1 | PriceCollectionEnabled, EnablePriceSchedule | Control coffee price collection. |
| TV2 | ScheduleState | Enable or disable periodic analysis schedules. |
| TV2 | ExternalSourceTableName, ExternalSourceTableArn, ExternalSourceStreamArn | Connect to the TV1 source table. |
| TV2 | ExternalQueueUrl, ExternalQueueArn | Connect to the TV4 queue. |
| TV3 | RepositoryMode | Choose between fixture or dynamo mode. |
| TV3 | ConfigurationTableName, InsightsTableName | Connect to TV2 data tables. |
| TV4 | Phase | Choose between base or worker phase. |
| TV4 | EnablePolling, SendMode | Control queue polling and email sending. |

Table names, ARNs, Queue URLs, and API URLs are taken from CloudFormation Outputs during deployment rather than hardcoded from another account.

#### Step 3. Prepare Amazon SES Settings

For the email notification exercises, you need:

* A verified sender identity in SES in the Singapore Region.
* A check on your SES sandbox status and sending limits.
* Recipient addresses that meet SES sending rules.
* Dry-run mode enabled during initial setup.
* Live email sending enabled only after checking the data, email content, and recipient list.

### 5.3.5. Verify the Development Environment

From the repository root, validate the four SAM templates:

```powershell
sam validate --lint -t data-collection/template.yaml
sam validate --lint -t analytics/template.yaml
sam validate --lint -t web-api/infrastructure/template.yaml
sam validate --lint -t notification/template.yaml
```

The AWS SAM CLI lets you pass a template path with the -t flag to check template validity before deploying.

Expected result: All templates pass validation. If any errors or warnings appear, fix them before moving on to build and deploy.

<!-- TODO: Add a screenshot of the SAM Validate output for the four subsystems (Figure 5.5) here -->
