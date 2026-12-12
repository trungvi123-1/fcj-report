---
title: "Week 10 – Building ImageGuard"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Goals for the week

Turn the proposal into a working system and write the workshop guide while building, so the steps and screenshots match the real configuration.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 16/11 | Created the S3 buckets with Block Public Access and lifecycle rules, the DynamoDB table, the SNS topic, the SQS DLQ and the least-privilege role for `process-image`. | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/s3/> |
| Tue 17/11 | Deployed `process-image` with the S3 event trigger, retries and DLQ, set the environment variables and tested it with sample images. | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/lambda/> |
| Wed 18/11 | Created the Cognito user pool, the API Gateway HTTP API with a JWT authorizer and the CloudFront distribution in front of the S3 site using OAC. | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/cognito/> |
| Thu 19/11 | Configured CloudWatch logs, metrics, alarms and the dashboard; wrote the testing, cost and clean-up sections and captured screenshots. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| Fri 20/11 | Reviewed the architecture with the mentor: Region choice, no VPC, least privilege and cost. Applied the feedback to the guide. | 20/11/2026 | 20/11/2026 | - |

### Results

- The flow worked end to end: sign in, upload through a presigned URL, moderate and label, store the result and show it on the page.
- Keeping the upload outside API Gateway made the design simpler and cheaper.
- Each component received only the permissions it needed, which made the review with the mentor much shorter.
- The guide was complete enough for someone else to follow.

### Notes for next week

The report itself is next. I need to separate the shared team material from the sections I have to write personally.
