---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 objectives

- Build the ImageGuard workshop with the team, from foundation resources to monitoring.
- Finish the bilingual workshop documentation and review the architecture before submission.

### Tasks carried out this week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | Build the foundation resources with the team: S3 buckets (block public access, lifecycle), DynamoDB table, SNS topic, SQS DLQ and a least-privilege IAM role for the `process-image` Lambda. | 16/11/2026 | 16/11/2026 | <https://workshop-sample.awsfcaj.com/> |
| Tue | Deploy the `process-image` Lambda with the S3 event, configure retries/DLQ, update the environment variables and test with sample images. | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/lambda/> |
| Wed | Create the Cognito user pool, the API Gateway HTTP API with a JWT authorizer, and the static site on S3 delivered through CloudFront (OAC). | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/apigateway/> |
| Thu | Configure CloudWatch logs/metrics/alarms/dashboard; write the bilingual workshop guide (step-by-step, testing, cost, clean-up) and capture screenshots. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| Fri | Review the architecture and prepare answers for the mentor (Region choice, no VPC, least privilege, cost estimate); apply feedback to the documentation. | 20/11/2026 | 20/11/2026 | - |

### Week 10 results

- The ImageGuard pipeline runs end-to-end: sign in → upload an image → Rekognition moderation/labeling → DynamoDB → display on the web page.
- Violating-image email alerts and the CloudWatch alarms work; the bilingual workshop guide is complete.
- Understood the deployment workflow and the points to watch when operating a serverless system.
