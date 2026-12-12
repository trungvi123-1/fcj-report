---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Focus of the week

The Security pillar of the AWS Well-Architected Framework: identity, encryption, threat detection and private connectivity. Alongside it, I started collecting material for the first technical blog post.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 12/10 | Studied advanced IAM: permission boundaries, Service Control Policies, policy condition keys and IAM Identity Center. | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue 13/10 | Studied KMS — symmetric and asymmetric CMKs, envelope encryption and key policies — together with Secrets Manager and SSM Parameter Store. | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed 14/10 | Studied AWS WAF managed rules and rate limiting, AWS Shield and Amazon GuardDuty as the threat-detection layer. | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu 15/10 | Studied VPC gateway endpoints for S3 and DynamoDB, interface endpoints through PrivateLink, and endpoint policies. | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri 16/10 | Read reference material and collected candidate topics for the first technical blog post. | 16/10/2026 | 16/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### What I got out of it

- Permission boundaries and SCPs answer different questions: what a principal may do at all, versus what an account may do inside an organisation.
- Envelope encryption explains why KMS keys never leave the service while the data key travels with the object.
- WAF, Shield and GuardDuty are complementary layers — perimeter filtering, DDoS absorption and behavioural detection.
- A gateway endpoint is not the same as an interface endpoint, and choosing the right one changes both the route table and the cost.

### Carried into next week

No lab was due this week, so the notes went straight into the security section of the workshop proposal draft; next week moved to observability and serverless.
