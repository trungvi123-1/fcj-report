---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Focus of the week

Observability first — CloudWatch, CloudTrail and Systems Manager — then serverless with AWS Lambda and Amazon API Gateway. The two halves met in the Friday lab, where a small CRUD API had to be monitored like a real service.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 19/10 | Studied CloudWatch metrics, alarms, metric filters and Logs Insights, then CloudTrail as the audit trail of API activity. | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue 20/10 | Studied Systems Manager: Session Manager, Patch Manager and Run Command, with the idea of managing a fleet without opening port 22. | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed 21/10 | Studied Lambda: the execution model, triggers, execution roles, memory and timeout, cold starts and Layers. | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu 22/10 | Studied API Gateway: REST versus HTTP APIs, integrations, Lambda proxy integration, CORS, throttling and usage plans. | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri 23/10 | Built a serverless CRUD API with API Gateway, a Python Lambda and DynamoDB; wrote structured logs to CloudWatch, added an SNS alarm and tested the endpoints with curl. | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### What I got out of it

- CloudWatch answers "is it healthy?" while CloudTrail answers "who changed it?" — both are needed and neither replaces the other.
- An alarm without a metric filter on real logs is just decoration; the useful pattern is log event → metric → alarm → notification.
- Lambda's execution role and resource policy are separate permissions, which explains a few confusing 403s during the lab.
- API Gateway proxy integration is the shortest path from an HTTP request to a handler, but it also means the handler owns validation and error mapping.

### Carried into next week

The CRUD lab was completed on Friday; next week moved to event-driven architecture and the first proposal draft.
