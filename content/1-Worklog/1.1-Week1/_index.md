---
title: "Week 1 Worklog"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Focus of the week

My first week at FCAJ was about settling in and rebuilding the basics. I spent it understanding how AWS organises its infrastructure and how to work safely from day one — account security, cost control and the CLI — instead of rushing through as many services as possible.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 14/09 | Joined the FCAJ orientation, met my mentor and the other interns; went through the office rules, the check-in routine and the weekly working rhythm. | 14/09/2026 | 14/09/2026 | - |
| Tue 15/09 | Reviewed cloud computing concepts and the AWS global infrastructure (Region, Availability Zone, Edge Location); created a Free Tier account, enabled MFA and set a Budgets alert before touching any service. | 15/09/2026 | 15/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed 16/09 | Studied IAM users, groups, roles and policies together with the least-privilege principle; installed the AWS CLI, configured the access key and default Region, then checked the identity with `aws sts get-caller-identity`. | 16/09/2026 | 16/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu 17/09 | Went through the EC2 building blocks — instance families, AMIs, key pairs, security groups and Elastic IP — and compared SSH, EC2 Instance Connect and Session Manager as ways to reach a server. | 17/09/2026 | 17/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri 18/09 | Hands-on: launched a Linux EC2 instance, connected over SSH, created an EBS volume, attached and mounted it, and finished with a snapshot. | 18/09/2026 | 18/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### What I got out of it

- A working AWS account with MFA, a budget alert and a configured CLI — the baseline I kept using for the rest of the internship.
- A clear mental model of Region/AZ/Edge Location and of IAM as the first security layer of every system.
- The practical difference between an EBS volume and a snapshot, and why security groups are stateful while NACLs are not.
- A first habit worth keeping: anything I do in the console, I try to repeat as a CLI command so the action is reproducible and easy to write down.

### Carried into next week

The EC2 and EBS lab was completed on Friday; next week I moved on to VPC networking and Amazon S3.
