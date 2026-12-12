---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Focus of the week

Build week. The team turned the proposal into a working system and wrote the workshop documentation in parallel, so that every configuration step was captured while it was still fresh.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 16/11 | Built the foundation resources: S3 buckets with Block Public Access and lifecycle rules, the DynamoDB table, the SNS topic, the SQS DLQ and a least-privilege IAM role for `process-image`. | 16/11/2026 | 16/11/2026 | <https://workshop-sample.awsfcaj.com/> |
| Tue 17/11 | Deployed the `process-image` Lambda with the S3 event trigger, configured retries and the DLQ, set the environment variables and tested with sample images. | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/lambda/> |
| Wed 18/11 | Created the Cognito user pool, the API Gateway HTTP API with a JWT authorizer, and the static site on S3 delivered through CloudFront with OAC. | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/apigateway/> |
| Thu 19/11 | Configured CloudWatch logs, metrics, alarms and the dashboard; wrote the bilingual guide for testing, cost and clean-up and captured the screenshots. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| Fri 20/11 | Reviewed the architecture with the mentor — Region choice, no VPC, least privilege, cost — and applied the feedback to the documentation. | 20/11/2026 | 20/11/2026 | - |

### What I got out of it

- The end-to-end flow worked as designed: sign in, upload through a presigned URL, moderate and label, store in DynamoDB, display the result.
- Keeping the upload off API Gateway kept the architecture simpler and cheaper than the first sketch.
- Least privilege is not one policy: each component received only the actions it needed, which made the permission review much easier.
- Writing the guide while building caught several small UI changes that would have been lost otherwise.

### Carried into next week

The pipeline and the guide were complete; next week shifted to the personal report itself.
