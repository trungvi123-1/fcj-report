---
title: "Week 1 – Starting with guardrails"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Goals for the week

My first week was about building a safe base. I wanted an AWS account I could experiment in without surprises, a clear picture of IAM, and enough CLI confidence to stop relying only on the console.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 14/09 | Attended the FCAJ orientation; met the mentor and the other interns; noted the check-in rules and the weekly schedule. | 14/09/2026 | 14/09/2026 | - |
| Tue 15/09 | Created the Free Tier account, turned on MFA and set a Budgets alert; spent the rest of the day on cloud basics and the Region/AZ/Edge Location model. | 15/09/2026 | 15/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed 16/09 | Worked through IAM users, groups, roles and policies; installed the AWS CLI, configured a profile and confirmed it with `aws sts get-caller-identity`. | 16/09/2026 | 16/09/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/> |
| Thu 17/09 | Read about EC2 instance families, AMIs, key pairs, security groups and Elastic IP; compared SSH, Instance Connect and Session Manager. | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/ec2/> |
| Fri 18/09 | Launched a Linux instance, connected over SSH, added and mounted an EBS volume, then took a snapshot. | 18/09/2026 | 18/09/2026 | <https://docs.aws.amazon.com/ebs/> |

### Results

- The account has MFA, a budget alert and a working CLI profile.
- I can explain the difference between an EBS volume and a snapshot, and why a security group is stateful.
- The lab worked end to end; the only slow part was the first SSH connection.

### Notes for next week

Next week is networking and S3. I want to draw the VPC before building it so the route table makes sense.
