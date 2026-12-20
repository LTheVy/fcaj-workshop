---
title: "Worklog Week 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Weekly Objectives

* Complete Compute Essentials with Amazon EC2.
* Practice launching, configuring and connecting to EC2 instances running Windows and Linux.
* Learn EC2 administration tasks such as changing instance types, managing EBS snapshots and creating custom AMIs.
* Practice deploying web applications on Linux and Windows EC2 instances.
* Complete Instance Profiling with IAM Roles for EC2.
* Learn how applications running on EC2 access AWS services through IAM roles.
* Compare access-key authentication with IAM roles.
* Practice granting EC2 access to Amazon S3 and verifying temporary credential issuance.

### Tasks

| Day | Task | Start Date | Completion Date | Resources |
| --- | --- | --- | --- | --- |
| 2 | - Launch a Microsoft Windows Server 2025 EC2 instance.<br>- Study AMI and instance-type selection.<br>- Create a key pair and configure network settings and security groups.<br>- Connect using RDP.<br>- Retrieve and decrypt the administrator password using the key pair. | 19/10/2026 | 19/10/2026 | [Compute Essentials with Amazon EC2](https://000004.awsfcaj.com/) |
| 3 | - Launch an Amazon Linux 2023 instance.<br>- Configure the instance, key pair and security group.<br>- Connect using SSH through MobaXterm or PuTTY.<br>- Learn to use the public IPv4 address and the default `ec2-user` account. | 20/10/2026 | 20/10/2026 | [Compute Essentials with Amazon EC2](https://000004.awsfcaj.com/) |
| 4 | - Practice EC2 administration: change instance type, create and manage EBS snapshots, create a custom AMI and launch from it.<br>- Study Windows and Linux key-pair recovery methods. | 21/10/2026 | 21/10/2026 | [Compute Essentials with Amazon EC2](https://000004.awsfcaj.com/) |
| 5 | - Review the AWS User Management application deployment process.<br>- Study LAMP, MySQL, phpMyAdmin and Node.js on Linux, and XAMPP and Node.js on Windows.<br>- Review environment setup, database configuration and Node.js deployment. | 22/10/2026 | 22/10/2026 | [Compute Essentials with Amazon EC2](https://000004.awsfcaj.com/) |
| 6 | - Complete Instance Profiling with IAM Roles for EC2.<br>- Create an EC2 instance and S3 bucket.<br>- Compare IAM user access keys with IAM roles.<br>- Create `EC2RoleS3Upload`, attach a policy and upload a file using Python Boto3.<br>- Study temporary credentials through EC2 instance profiles and AWS STS. | 23/10/2026 | 23/10/2026 | [Instance Profiling with IAM Roles for EC2](https://000048.awsfcaj.com/) |

### Outcomes

* Amazon EC2:
  * Completed the EC2 workshop.
  * Launched and connected to Windows Server 2025 and Amazon Linux 2023 instances using RDP and SSH.
  * Practiced changing instance types, managing EBS snapshots and creating custom AMIs.
  * Learned basic web-application deployment on Linux and Windows EC2 instances.
* EC2 IAM roles:
  * Completed the EC2 instance-profiling workshop.
  * Compared IAM user access keys with IAM role credentials.
  * Used an IAM role and Python Boto3 to upload a file to S3.
  * Learned temporary credentials through instance profiles and AWS STS.
  * Recognized the security benefit of IAM roles over storing access keys in source code.
