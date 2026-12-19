---
title : "Web and Backend API (TV3)"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

#### Introducing the TV3 Module (`BackendApi` & Frontend SPA)

The **Web & Backend API** module (branch `feature/tv3-web-api`, directory `web-api/`), developed by TV3 (Lục Thế Vỹ), delivers the public web application and read-only HTTP endpoints backed by TV2's `Configuration` and `RegionalInsights` tables.

The module comprises:

+ **Amazon API Gateway (HTTP API, `$default` stage):** Exposes three public `GET` routes with CORS scoped to the CloudFront distribution domain.
+ **AWS Lambda (`agripulse-<env>-tv3-api`):** Switches between `fixture` (DEV) and `dynamo` (INT) repositories, normalizes nested TV2 fields, re-evaluates freshness (`apply_freshness`), and returns `Cache-Control: no-store`.
+ **Private Amazon S3 & Amazon CloudFront (OAC):** Hosts the compiled React/Vite bundle in a bucket with `PublicAccessBlockConfiguration` enabled, accessible exclusively through **CloudFront Origin Access Control (OAC)** with SigV4 signing.

#### Content

1. [Backend API Design, Freshness Checks, and Local Tests](5.5.1-backend-api/)
2. [Deploy the Application Stack (HTTP API, Lambda, S3, CloudFront)](5.5.2-deploy-application/)
3. [Build the React SPA and Sync to Private S3 / CloudFront OAC](5.5.3-frontend-cloudfront/)
4. [Verify HTTP API Endpoints and Public Web UI](5.5.4-test-web/)
