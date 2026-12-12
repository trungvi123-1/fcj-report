---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Focus of the week

Event-driven architecture — SQS, SNS, EventBridge and Step Functions — and the first full draft of the workshop proposal with the team.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 26/10 | Studied Amazon SQS: standard versus FIFO queues, visibility timeout, long polling and Dead-Letter Queues; then SNS topics, fan-out and subscription types. | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue 27/10 | Studied EventBridge event buses, patterns and rules, then Step Functions state machines with retries and error handling. | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed 28/10 | Worked with the team on Proposal v1.0: problem statement, objectives, a preliminary architecture, an initial cost estimate and the main risks. | 28/10/2026 | 28/10/2026 | <https://workshop-sample.awsfcaj.com/> |
| Thu 29/10 | Re-read the messaging notes and mapped what could go wrong in an image pipeline: retries, duplicate events, poison messages. | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri 30/10 | Finished the proposal sections assigned to me, wrote down the open questions for the mentor and started collecting references for Blog 1. | 30/10/2026 | 30/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### What I got out of it

- A visibility timeout that is too short turns a slow consumer into duplicate work; a DLQ is how a queue admits that it cannot process something.
- SNS is for broadcasting, SQS is for buffering — a fan-out design usually needs both.
- Step Functions makes retries and error branches visible instead of hiding them inside code.
- Writing the proposal forced the team to agree on scope before architecture, which saved rework later.

### Carried into next week

Proposal v1.0 was handed in; next week added Infrastructure as Code, the Hugo report site, a Bedrock trial and the three team blogs.
