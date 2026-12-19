---
title : "Build the React SPA and Sync to Private S3 / CloudFront OAC"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.5.3 </b> "
---

#### Objective

Compile the React/Vite bundle pointing to the live HTTP API (`VITE_API_URL`), sync static assets to the private S3 bucket, invalidate CloudFront cache, and verify S3 Block Public Access + CloudFront Origin Access Control (OAC).

#### 1. Build the Frontend Bundle with Live `$ApiUrl`

In `frontend/src/App.jsx`, setting `VITE_API_URL` at build time switches fetching from `/fixtures/regions/...` to the live API Gateway URL:

```powershell
cd D:\AWS\AgriPulse-team\tv3-web-api\web-api\frontend
npm ci
$env:VITE_API_URL = $ApiUrl
npm run build
```

**Expected result:** Vite compiles cleanly into `dist/`.

#### 2. Sync `dist/` to Private S3 and Invalidate CloudFront Cache

1. Upload `dist/` to `$BucketName`:

```powershell
aws s3 sync dist "s3://$BucketName" --delete --region ap-southeast-1 --profile agripulse
```

2. Trigger a CloudFront invalidation so edge locations serve the fresh bundle:

```powershell
aws cloudfront create-invalidation `
  --distribution-id $DistributionId `
  --paths "/*" `
  --profile agripulse
```

3. Open the [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/buckets?region=ap-southeast-1) → select `$BucketName` → **Objects** tab.
**Expected result:** The bucket lists `assets/`, `favicon.svg`, `fixtures/`, `icons.svg`, and `index.html`.

![Frontend Objects in S3](/images/5-Workshop/5.5-Web-API/frontend-build-sync.png)

#### 3. Verify Private S3 Permissions and CloudFront OAC

1. Switch to the **Permissions** tab of `$BucketName`.
2. Confirm **Block all public access** is **On**, and **Bucket policy** grants `s3:GetObject` exclusively to `cloudfront.amazonaws.com` scoped by `AWS:SourceArn`.

**Expected result:** Direct S3 object URLs return `403 AccessDenied`, whereas `$WebUrl` serves the SPA over HTTPS.

![S3 Block Public Access and OAC Policy](/images/5-Workshop/5.5-Web-API/cloudfront-oac-policy.png)

{{% notice warning %}}
**Troubleshooting:** If `$WebUrl` still displays fixture data or CORS errors, confirm `$env:VITE_API_URL` was set in the same PowerShell session right before `npm run build`, then re-run `aws s3 sync` and `create-invalidation`.
{{% /notice %}}
