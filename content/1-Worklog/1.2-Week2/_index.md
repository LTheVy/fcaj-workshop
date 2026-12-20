---
title: "Worklog Week 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Weekly Objectives

* Complete the AWS IAM workshop, focusing on IAM users, groups, policies, roles and Switch Role.
* Practice granting an IAM user permission to assume an IAM role with a different permission scope.
* Learn about and prepare AWS network environments with Amazon VPC.
* Create core network components: VPC, subnets, Internet Gateway, route tables and security groups.
* Enable VPC Flow Logs for network monitoring.

### Tasks

| Day | Task | Start Date | Completion Date | Resources |
| --- | --- | --- | --- | --- |
| 2 | - Review AWS IAM.<br>- Study IAM users, groups, policies and roles.<br>- Practice creating an Admin Group and Admin User, then signing in to the AWS Management Console. | 05/10/2026 | 05/10/2026 | [AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/) |
| 3 | - Create IAM role `AdminRole` and IAM user `OperatorUser`.<br>- Compare directly assigned permissions with permissions granted through an IAM role. | 06/10/2026 | 06/10/2026 | [AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/) |
| 4 | - Use Switch Role: create the inline policy `AllowSwitchAdminPolicy`, grant `sts:AssumeRole` for `AdminRole`, then sign in as `OperatorUser`, switch to `AdminRole`, verify `AdministratorAccess` and switch back. | 07/10/2026 | 07/10/2026 | [AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/) |
| 5 | - Begin the Amazon VPC preparation section.<br>- Create a VPC with IPv4 CIDR `10.10.0.0/16`, configure DNS resolution and DNS hostnames.<br>- Create public and private subnets across `ap-southeast-1a` and `ap-southeast-1b`. | 08/10/2026 | 08/10/2026 | [Amazon Virtual Private Cloud (VPC)](https://000003.awsfcaj.com/) |
| 6 | - Finish VPC preparation: create and attach an Internet Gateway, configure route tables and subnet associations, create security groups and enable VPC Flow Logs.<br>- Review all components in the VPC resource map. | 09/10/2026 | 09/10/2026 | [Amazon Virtual Private Cloud (VPC)](https://000003.awsfcaj.com/) |

### Outcomes

* AWS IAM:
  * Completed the AWS IAM workshop and created IAM groups, users and roles.
  * Built an authorization model with `AdminRole` and `OperatorUser`.
  * Learned how to use an inline policy to grant `sts:AssumeRole`.
  * Practiced signing in with `OperatorUser` and switching to `AdminRole`.
  * Learned temporary credential issuance and the security benefits of role switching.
  * Understood how to restore the original identity after completing assumed-role work.
* Amazon VPC:
  * Completed the Amazon VPC preparation section.
  * Created a VPC and configured an IPv4 CIDR block.
  * Created two public subnets and two private subnets.
  * Configured an Internet Gateway and route tables.
  * Created security groups to control traffic.
  * Enabled VPC Flow Logs for traffic monitoring.
  * Built a basic understanding of the relationships between VPC components.
