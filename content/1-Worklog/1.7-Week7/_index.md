---
title: "Week 7 – Queues, events and a proposal on paper"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Goals for the week

Understand how services talk to each other without waiting, then turn the workshop idea into a proposal the team could actually follow.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 26/10 | Studied SQS standard and FIFO queues, visibility timeout, long polling and DLQs; then SNS topics, fan-out and subscription types. | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/sqs/> |
| Tue 27/10 | Studied EventBridge event buses, patterns and rules, then Step Functions state machines with retries and error branches. | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/step-functions/> |
| Wed 28/10 | Drafted Proposal v1.0 with the team: problem, objectives, a first architecture, cost assumptions and risks. | 28/10/2026 | 28/10/2026 | <https://workshop-sample.awsfcaj.com/> |
| Thu 29/10 | Mapped the failure cases of an image pipeline: duplicate events, retries, poison messages and what should go to a DLQ. | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html> |
| Fri 30/10 | Finished my proposal sections, listed open questions for the mentor and started gathering references for Blog 1. | 30/10/2026 | 30/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### Results

- A short visibility timeout can turn a slow consumer into duplicate work; a DLQ makes that visible.
- SNS broadcasts, SQS buffers. A fan-out design often needs both.
- Step Functions is useful when the retry logic should be visible outside the code.
- Writing the proposal first forced the team to agree on scope before arguing about services.

### Notes for next week

Next week adds CloudFormation and SAM, sets up the report site and publishes the three team blogs. Bedrock is also on the list, but the quota may be a problem.
