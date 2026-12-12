---
title: "Week 5 – Security beyond the checkbox"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Goals for the week

Security was the theme, but I did not want to memorise a list of services. I wanted to see the layers: who can do what, how data is protected, how bad traffic is filtered and how private traffic stays private. I also started looking for a topic for the first blog post.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 12/10 | Studied permission boundaries, SCPs, policy condition keys and IAM Identity Center; wrote a short note on when each one is the right tool. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| Tue 13/10 | Studied KMS key types, envelope encryption, key policies, Secrets Manager and SSM Parameter Store. | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/kms/> |
| Wed 14/10 | Studied WAF managed rules and rate limiting, Shield and GuardDuty; drew the difference between prevention and detection. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/waf/> |
| Thu 15/10 | Studied VPC gateway endpoints for S3 and DynamoDB, interface endpoints through PrivateLink and endpoint policies. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/privatelink/> |
| Fri 16/10 | Collected references and possible angles for the first blog post; kept the security notes for the workshop proposal. | 16/10/2026 | 16/10/2026 | <https://aws.amazon.com/blogs/security/> |

### Results

- Permission boundaries limit a principal; SCPs limit an account inside an organisation. They are not interchangeable.
- Envelope encryption made the KMS model click: the data key does the work, the CMK protects the data key.
- WAF and GuardDuty answer different questions: "should this request arrive?" and "is something behaving strangely?"
- A gateway endpoint is not an interface endpoint, and the choice affects routing as well as cost.

### Notes for next week

Next week is observability and serverless. I want to build the CRUD lab with logs and an alarm from the start, not add them at the end.
