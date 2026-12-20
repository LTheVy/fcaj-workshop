---
title: "Backend API & Web Application"
date: 2026-12-19
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### 5.7.1. Overview

The Backend API & Web Application subsystem (TV3) serves analytical data and provides an interactive web interface for AgriPulse users.

It is deployed using a serverless architecture with Amazon API Gateway and AWS Lambda for the API, Amazon S3 to host the frontend build, and Amazon CloudFront to deliver the website over HTTPS.

Main capabilities include:

* Showing coffee prices by region.
* Showing current weather and hourly forecasts.
* Providing suitable weather windows for farming activities.
* Showing 7-day and 14-day water balance results.
* Showing weather forecast verification metrics.
* Providing coffee care recommendations.
* Displaying data freshness status and expiration details.

<!-- TODO: Add the Backend API and Web Application architecture diagram (Figure 5.28 - draw.io) here -->

The architecture separates two access flows:

* Website loading flow: User -> CloudFront -> Amazon S3.
* Data query flow: Browser -> API Gateway -> AWS Lambda -> DynamoDB.

CloudFront delivers the frontend assets, while the browser calls the HTTP API directly using the configured API URL.

### 5.7.2. Prepare the Web Application Module

TV3 uses Python 3.12 for the Backend and React/Vite for the Frontend.

#### Folder Structure

```text
web-api/
|-- backend/
|   |-- src/
|   |   |-- handlers/
|   |   |-- repositories/
|   |   |-- services/
|   |   |-- utils/
|   |-- tests/
|   |-- requirements.txt
|-- fixtures/
|-- frontend/
|   |-- public/
|   |-- src/
|   |-- package.json
|-- infrastructure/
|   |-- template.yaml
|-- README.md
```

#### Step 1. Set Up the Backend

```powershell
cd D:\AWS\project_agripulse\web-api

py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install -r backend/requirements.txt
```

Run unit tests:

```powershell
python -m unittest discover `
  -s backend/tests `
  -p "test_*.py" -v
```

#### Step 2. Set Up the Frontend

```powershell
cd frontend

npm install
npm run lint
npm run build
```

Start the local dev server:

```powershell
npm run dev
```

During local development, the frontend can use fixture data to test the UI without connecting to AWS services.

![TV3 backend unit test results](/images/5-Workshop/5.5-Web-API/tv3-backend-tests.png "TV3 backend unit test results (Figure 5.29a)")

![Frontend build and S3 sync output](/images/5-Workshop/5.5-Web-API/frontend-build-sync.png "Frontend build and S3 sync output (Figure 5.29b)")

### 5.7.3. Deploy Application Infrastructure

This subsystem uses AWS SAM to manage its application infrastructure.

| Component | DEV | INT |
| --- | --- | --- |
| Stack name | agripulse-dev-tv3 | agripulse-int-application |
| Repository mode | fixture | dynamo |
| Data source | Test fixture data | TV2 DynamoDB tables |
| Lambda | agripulse-dev-tv3-api | agripulse-int-tv3-api |

#### Step 1. Validate and Build

```powershell
cd D:\AWS\project_agripulse\web-api\infrastructure

sam validate --lint
sam build
```

#### Step 2. Deploy DEV

```powershell
sam deploy `
  --stack-name agripulse-dev-tv3 `
  --region ap-southeast-1 `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --parameter-overrides `
    Environment=dev `
    RepositoryMode=fixture
```

#### Step 3. Deploy INT

Once TV2 has deployed the Configuration and RegionalInsights tables, run:

```powershell
sam deploy `
  --stack-name agripulse-int-application `
  --region ap-southeast-1 `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --parameter-overrides `
    Environment=int `
    RepositoryMode=dynamo `
    ConfigurationTableName=agripulse-int-tv2-Configuration `
    InsightsTableName=agripulse-int-tv2-RegionalInsights
```

#### Step 4. Check CloudFormation Outputs

```powershell
aws cloudformation describe-stacks `
  --stack-name agripulse-int-application `
  --region ap-southeast-1 `
  --query "Stacks[0].Outputs"
```

Key outputs include:

| Output | Purpose |
| --- | --- |
| ApiUrl | HTTP API endpoint URL |
| WebUrl | CloudFront website URL |
| BucketName | S3 bucket storing frontend files |
| DistributionId | CloudFront Distribution ID |

![TV3 SAM deploy output](/images/5-Workshop/5.5-Web-API/tv3-sam-deploy.png "TV3 SAM deploy output (Figure 5.30a)")

![TV3 CloudFormation stack outputs](/images/5-Workshop/5.5-Web-API/tv3-stack-outputs.png "TV3 CloudFormation stack outputs (Figure 5.30b)")

### 5.7.4. Configure AWS Lambda Backend

The BackendApi Lambda function receives requests from API Gateway, queries DynamoDB, and formats the response for the frontend.

#### Lambda Configuration

| Attribute | Value |
| --- | --- |
| Function name | agripulse-int-tv3-api |
| Runtime | Python 3.12 |
| Memory | 256 MB |
| Timeout | 10 seconds |
| Handler | src.handlers.api_handler.lambda_handler |

#### Environment Variables

| Environment Variable | Role |
| --- | --- |
| REPOSITORY_MODE | Selects Fixture or DynamoDB mode |
| CONFIGURATION_TABLE | Configuration table name |
| INSIGHTS_TABLE | RegionalInsights table name |

The backend uses the Repository Pattern to separate data access logic from API request handling (API Handler -> Repository Layer -> Fixture Repository in DEV or DynamoDB Repository in INT).

<!-- TODO: Add a diagram of data access between DEV and INT environments (Figure 5.31) here -->

This lets you test the backend independently before moving to the integrated environment.

### 5.7.5. Configure Amazon API Gateway

Amazon API Gateway exposes HTTP endpoints so the frontend can query regional insights.

#### API Configuration

| Attribute | Configuration |
| --- | --- |
| API type | HTTP API |
| Stage | $default |
| Integration | AWS Lambda |
| Route | GET /regions/{id}/{resource} |
| CORS allowed origin | CloudFront website domain |
| CORS methods | GET, OPTIONS |
| CORS headers | Content-Type |

HTTP API is a good fit for straightforward read endpoints in a serverless application.

#### API Endpoints

| Method | Endpoint | Function |
| --- | --- | --- |
| GET | /regions/{id}/briefing | Retrieve the full regional briefing |
| GET | /regions/{id}/price | Retrieve coffee price data |
| GET | /regions/{id}/weather | Retrieve weather and related analytics |

#### Region Parameters

| Region ID | Area |
| --- | --- |
| dl-bmt | Buon Ma Thuot |
| dl-bh | Buon Ho |
| dn-gn | Gia Nghia |
| ld-dl | Di Linh |
| gl-pl | Pleiku |

The API also supports earlier province-level Region IDs for backward compatibility.

#### Test the API

Set $ApiUrl to the value returned in CloudFormation Outputs.

```powershell
$ApiUrl = "YOUR_API_URL"

Invoke-RestMethod `
  -Uri "$ApiUrl/regions/dl-bmt/briefing" `
  -Method Get
```

Test individual endpoints:

```powershell
Invoke-RestMethod -Uri "$ApiUrl/regions/dl-bmt/price"

Invoke-RestMethod -Uri "$ApiUrl/regions/dl-bmt/weather"
```

#### HTTP Status Codes

| Status code | Meaning |
| --- | --- |
| 200 OK | Data returned successfully |
| 404 Not Found | Region or resource does not exist |
| 405 Method Not Allowed | Unsupported HTTP method reaching the handler |
| 503 Service Unavailable | No suitable data available to return |

API responses include Cache-Control: no-store to prevent clients from reusing stale analytical data.

![API curl test response](/images/5-Workshop/5.5-Web-API/api-curl-test.png "API curl test response (Figure 5.32)")

### 5.7.6. Integrate DynamoDB and Data Freshness

BackendApi does not collect data or recalculate analytics directly. Instead, it reads the outputs prepared in advance by AnalysisEngine.

Configuration query:

```json
{
  "PK": "REGIONS",
  "SK": "REGION#dl-bmt"
}
```

RegionalInsights query:

```json
{
  "PK": "REGION#dl-bmt",
  "SK": "BRIEFING#LATEST"
}
```

The backend structures the following data groups before returning them to the frontend:

| Data Group | Content |
| --- | --- |
| Region metadata | Region details and version |
| Price | Price, changes, SMA7, and SMA30 |
| Weather | Current weather and forecast |
| Weather Windows | Suitable periods for farming activities |
| Water Balance | 7-day and 14-day water balance |
| Verification | Forecast verification metrics |
| Advice | Cultivation recommendations |
| Freshness | Freshness status and expiration time |

#### Data Freshness

The backend runs an extra freshness check at query time:

| Condition | Resulting Status |
| --- | --- |
| Briefing older than 60 minutes | STALE |
| Briefing older than 120 minutes | UNAVAILABLE |
| Briefing expired | UNAVAILABLE |
| Weather data older than 4 hours | Weather marked STALE |
| Weather data older than 6 hours | Briefing marked UNAVAILABLE |
| Missing required temperature or rainfall | May switch to UNAVAILABLE |

This helps the frontend clearly tell the difference between available data and data that is still fresh enough to use.

### 5.7.7. Configure Amazon S3 Static Web Hosting

Amazon S3 stores the HTML, CSS, JavaScript, and static assets generated by the React/Vite build.

The bucket blocks all public access. Content is served only through Amazon CloudFront.

#### S3 Security Configuration

| Attribute | Configuration |
| --- | --- |
| Public access | Blocked |
| Object Ownership | BucketOwnerEnforced |
| Origin access | CloudFront OAC |
| IAM access | Scoped to required permissions |

#### Step 1. Build Frontend with the Live API URL

```powershell
cd D:\AWS\project_agripulse\web-api\frontend

$env:VITE_API_URL = $ApiUrl

npm run build
```

Vite reads VITE_API_URL at build time to set the Backend API address.

If this variable is not set, the frontend falls back to fixture data.

#### Step 2. Upload Frontend to S3

Set $BucketName to the bucket name from CloudFormation Outputs.

```powershell
$BucketName = "YOUR_FRONTEND_BUCKET"

aws s3 sync .\dist "s3://$BucketName" `
  --region ap-southeast-1
```

Do not apply any public ACL when uploading files.

![Frontend local fixture verification](/images/5-Workshop/5.5-Web-API/frontend-local-fixture.png "Frontend local fixture verification (Figure 5.33)")

### 5.7.8. Configure Amazon CloudFront

Amazon CloudFront delivers the website over HTTPS and blocks direct public access to S3.

#### CloudFront Configuration

| Attribute | Value |
| --- | --- |
| Origin | S3 Regional Domain Name |
| Default root object | index.html |
| Price class | PriceClass_200 |
| Viewer protocol policy | Redirect HTTP to HTTPS |
| Allowed methods | GET, HEAD, OPTIONS |
| Compression | Enabled |
| Origin Access Control | Enabled |
| Signing protocol | SigV4 |

<!-- TODO: Add a diagram of S3 access control via CloudFront OAC (Figure 5.34) here -->

The S3 Bucket Policy grants object read access only to the CloudFront Service Principal and restricts it to the matching Distribution ARN.

#### Clear Cache After Deployment

When deploying a new frontend version, run a CloudFront Invalidation:

```powershell
$DistributionId = "YOUR_DISTRIBUTION_ID"

aws cloudfront create-invalidation `
  --distribution-id $DistributionId `
  --paths "/*"
```

Once the Distribution finishes deploying, open the website using WebUrl from CloudFormation Outputs.

![CloudFront Origin Access Control and S3 bucket policy](/images/5-Workshop/5.5-Web-API/cloudfront-oac-policy.png "CloudFront Origin Access Control and S3 bucket policy (Figure 5.35)")

### 5.7.9. Dashboard Implementation

The AgriPulse Dashboard gives Robusta coffee farmers key regional information, accessed via WebUrl on Amazon CloudFront.

![AgriPulse Dashboard on CloudFront - Overview](/images/5-Workshop/5.5-Web-API/agripulse-web-ui.png "AgriPulse Dashboard on CloudFront - Overview")

![AgriPulse Dashboard on CloudFront - Details](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-2.png "AgriPulse Dashboard on CloudFront - Details")

UI features:

| Feature | Displayed Information |
| --- | --- |
| Coffee Prices | Current price, price changes, SMA7, and SMA30 |
| Weather | Temperature, humidity, rainfall, wind, and forecast |
| Farming Windows | Time periods with suitable weather conditions |
| Care Recommendations | Guidance based on approved business rules |
| Water Balance | ET0 and rainfall difference over 7 and 14 days |
| Forecast Verification | Accuracy, Recall, and MAE at 24h, 48h, and 72h |

When a user selects a region, the frontend calls /regions/{id}/briefing and displays all sections in one Dashboard.

The rain confirmation toggle is stored locally in the browser using localStorage. It does not update weather data on AWS.

### 5.7.10. Testing and Validation

Run validation checks after deploying the Backend API, S3 bucket, and CloudFront distribution.

| Test case | Expected result |
| --- | --- |
| TC-TV3-01 | Website is accessible via CloudFront |
| TC-TV3-02 | API returns HTTP 200 for a valid region |
| TC-TV3-03 | API returns HTTP 404 for a non-existent region |
| TC-TV3-04 | API returns HTTP 503 when no suitable data is available |
| TC-TV3-05 | Displays data across all 5 weather locations |
| TC-TV3-06 | Displays coffee price analysis |
| TC-TV3-07 | Displays weather forecast verification metrics |
| TC-TV3-08 | Displays No data available when values are missing |
| TC-TV3-09 | Displays expired data status when applicable |
| TC-TV3-10 | S3 blocks direct public access |
