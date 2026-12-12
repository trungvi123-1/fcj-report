---
title: "Week 6 – Making the system observable"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Goals for the week

Two goals: learn how to see what a system is doing, then build something serverless and watch it. CloudWatch, CloudTrail and Systems Manager came first; Lambda and API Gateway came second.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 19/10 | Studied CloudWatch metrics, alarms, metric filters and Logs Insights; then CloudTrail and the difference between monitoring and auditing. | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| Tue 20/10 | Studied Session Manager, Patch Manager and Run Command; tested a shell session without opening port 22. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/systems-manager/> |
| Wed 21/10 | Studied the Lambda execution model, triggers, execution roles, memory, timeout, cold starts and Layers. | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/lambda/> |
| Thu 22/10 | Studied REST versus HTTP APIs, Lambda proxy integration, CORS, throttling and usage plans. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/apigateway/> |
| Fri 23/10 | Built a CRUD API with API Gateway, Python Lambda and DynamoDB; wrote structured logs, added an SNS alarm and tested the routes with curl. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html> |

### Results

- CloudWatch tells me whether the service is healthy; CloudTrail tells me who changed it.
- An alarm needs a real signal behind it. The useful chain is log event → metric filter → alarm → notification.
- The Lambda execution role and the resource policy are separate permissions, which explained a 403 I hit during the lab.
- Session Manager is now my preferred way into an instance when SSH is not necessary.

### Notes for next week

Next week is event-driven architecture and the first proposal. I want to use the retry/DLQ idea in the workshop design.
