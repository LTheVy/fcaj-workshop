---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event Report: “FCAJ x FPTU: Cloud Mastery”

### 1. General Information

- **Event:** FCAJ x FPTU: Cloud Mastery
- **Co-organizers:** First Cloud AI Journey (FCAJ) and FPT University (FPTU)
- **Format:** Offline workshop with quizzes and interactive activities
- **Date and time:** December 12, 2026, 09:00–12:00
- **Venue:** 26th floor, Bitexco Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- **Role:** Participant

### 2. Event Objectives

- Strengthen practical knowledge of Cloud Operations (CloudOps) and AWS enterprise architecture at 300–400 level.
- Understand the gap between small classroom labs and enterprise environments with many development teams, compliance requirements, automation and failure recovery.
- Build an AWS operational mindset around security, multi-account networking, automation and high availability.
- Encourage exchange through quizzes and a final interactive challenge.

### 3. Speakers

- **Duy Khanh** – FCJ Admin
- **Phuc Khang** – FCAJ member
- **Le Tan Luc** – Cloud Native Engineer at LBC Corporation
- **Nguyen Van Duy Khiem** – DevOps Engineer at Style Solution
- **Do Hoang Hieu** – CloudOps Engineer

### 4. Key Highlights

#### Session 1: From Secure Code to Safe Release — Duy Khanh

- **CloudOps overview:** Managing AWS infrastructure for multiple development teams, including cost control, Infrastructure as Code (IaC), AWS IAM, Service Control Policies, AWS Config and incident monitoring.
- **Snyk and Shift Left Security:** Move security checks earlier in development. Snyk can scan source code for SQL and prompt injection, detect vulnerable dependencies and CVEs, recommend fixes and assess container base images and IaC.
- **Safe deployment strategies:** Big Bang deployment replaces the running version directly. Rolling, Blue-Green and Canary reduce risk through gradual replacement, parallel environments or limited early rollout.
- **LaunchDarkly and release control:** Separate deployment from release. Feature flags enable and disable features for specific user groups and allow rapid rollback without redeploying the application.

#### Session 2: CloudOps Automation — Build, Break, Heal — Phuc Khang

- **Operating-model shift:** Move from manual provisioning toward Self-service, Self-healing and Autonomous operations.
- **Build:** Use an Internal Developer Platform such as Backstage and Golden Paths to standardize code templates, Dockerfiles, Terraform, OIDC-based GitHub Actions, Amazon ECR, Amazon ECS Fargate, IAM and resource tags. Ephemeral environments can be created per pull request and removed when the PR closes or the TTL expires.
- **Break:** Use Chaos Engineering to test resilience through a Steady State, Hypothesis, Inject Fault and Observe cycle. AWS FIS can stop an ECS task while CloudWatch monitors and triggers an emergency stop.
- **Heal:** Implement Detect–Decide–Act–Verify. CloudWatch detects anomalies, EventBridge forwards events to Step Functions and Lambda or Systems Manager Automation performs rollback. The system then verifies recovery.
- **Agentic Ops:** Automation follows predefined rules, AIOps analyzes metrics and logs for recommendations, and Agentic Ops uses AI agents to investigate incidents, retrieve runbooks through RAG and propose actions with human approval for critical operations.

#### Session 3: Multi-Account Networking for Banking — Le Tan Luc and Nguyen Van Duy Khiem

- **AWS account isolation:** Banks separate accounts for mobile apps, payments, fraud, lending and data to support compliance and risk isolation.
- **VPC fundamentals:** Review CIDR blocks, route tables, security groups and network ACLs. AWS reserves five IPv4 addresses in every subnet.
- **VPC Peering and AWS Nitro:** Peering provides direct VPC connectivity without Internet routing and Nitro infrastructure strengthens network security. It lacks transitive routing and cannot scale easily; 10 VPCs require 45 peering connections and 20 require 190.
- **Transit Gateway and hub-and-spoke:** A centralized service supporting up to 5,000 attachments can be shared across an Organization using AWS RAM. Route table associations and propagations isolate Dev and Prod. Central Egress VPC components can provide NAT and firewall services. On-premises core banking systems can connect through Site-to-Site VPN or Direct Connect.
- **Inspection VPC and Gateway Load Balancer:** Use a dedicated Security account and inspection VPC to centralize traffic analysis. Firewall virtual machines run behind Gateway Load Balancer. Transit Gateway appliance mode maintains consistent routing across Availability Zones.
- **Solution selection:** Use VPC Peering for small simple deployments and Transit Gateway for many VPCs, environment isolation or on-premises integration.

#### Session 4: High Availability in Enterprise Systems — Do Hoang Hieu

- **Realistic Multi-AZ design:** A “Living or Falling” exercise showed that resources across multiple Availability Zones can still fail if a NAT Gateway or health check is a single point of failure.
- **Failure types and HA metrics:** Study instance failure, AZ failure and gray failure, where health checks remain green while the system is unhealthy. RTO, RPO, SLO and availability are essential design metrics.
- **Static stability and control/data planes:** Use N/(N-1) spare capacity so remaining resources absorb failure without waiting for the control plane to create replacements. Prefer prepared data-plane recovery.
- **Health checks and resilience testing:** Configure ALB and Auto Scaling health-check interval, grace period, deregistration delay and accepted HTTP codes carefully. Avoid treating 401, 403 or 404 as healthy in inappropriate scenarios. Use ARC Zonal Shift, AWS FIS and Resilience Hub to validate recovery.

#### Closing Quiz: “Defeat the Boss”

Participants used QR codes to answer event-review questions. The top five players received AWS hats and sticker sets.

### 5. Lessons and Applications

1. Integrate Shift Left Security and separate deploy from release by using Snyk, CI/CD security checks, Blue-Green or Canary deployment and feature flags.
2. Standardize CloudOps using Terraform or SAM, OIDC, ECS Fargate, least-privilege IAM and ephemeral environments. Automate failure testing and recovery with FIS, CloudWatch, EventBridge, Step Functions and Lambda.
3. Choose a multi-account network architecture based on scale. Use VPC Peering for a small system and Transit Gateway for larger, centralized or hybrid environments.
4. Build real High Availability by identifying RTO, RPO and SLO, removing single points of failure and validating recovery with zone shifts and chaos testing.
5. Continue learning modern CloudOps topics such as Internal Developer Platforms, Chaos Engineering, Self-healing and Agentic Ops.

### Event Photos

![Event photo](/images/4-EventParticipated/4.2-Event2/event2.jpg)
