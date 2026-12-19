---
title : "Configure Amazon SES Sandbox and Run Preflight"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.6.1 </b> "
---

#### Objective

Verify sender/recipient email addresses in **Amazon SES Sandbox** (`ap-southeast-1`), run TV4's unit tests, and inspect SES quotas using `lab.py preflight`.

#### 1. Verify Email Identities in Amazon SES (`ap-southeast-1`)

Because lab accounts run in **SES Sandbox**, both the sender (`SesFrom`) and real test recipient addresses must be verified before sending (except simulator tests to `success@simulator.amazonses.com`):

1. Open [Amazon SES Console (Singapore) → Identities](https://ap-southeast-1.console.aws.amazon.com/ses/home?region=ap-southeast-1#/identities).
2. Click **Create identity** → choose **Email address** → enter your sender address (e.g., `sender@example.com`) → **Create identity**.
3. Open that inbox and click the AWS verification link.
4. Repeat for any test recipient address if different from the sender.

**Expected result:** The **Identities** table shows **Identity status: Verified**.

![SES Verified Identities](/images/5-Workshop/5.6-Notification/ses-verified-identities.png)

#### 2. Set Up Virtual Environment, Run Unit Tests, and Run `preflight`

1. Move into `notification/`, create a Python 3.12 venv (with `botocore[crt]` if using `aws login`), and run `unittest`:

```powershell
cd D:\AWS\AgriPulse-team\tv4-notification\notification
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pip install "botocore[crt]"

$env:PYTHONPATH = "src"
python -m unittest discover -s tests -v
```

**Expected result:** All **28** TV4 unit tests pass (`OK`).

2. Run `preflight` (read-only STS and SESv2 inspection):

```powershell
python scripts/lab.py --profile agripulse preflight
```

**Expected result:** Outputs JSON showing `"region": "ap-southeast-1"`, `"sesSendingEnabled": true`, `"sesProductionAccess": false` (Sandbox), and `sendQuota` (`Max24HourSend: 200.0`, `MaxSendRate: 1.0`).

![Lab Preflight Output](/images/5-Workshop/5.6-Notification/lab-preflight-output.png)

{{% notice warning %}}
**Troubleshooting:** If `lab.py preflight` fails with `MissingDependencyException: ... botocore[crt]`, install it inside `notification\.venv` via `python -m pip install "botocore[crt]"` and rerun.
{{% /notice %}}
