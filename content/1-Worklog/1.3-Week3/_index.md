---
title: "Week 3 – Data, load and a day at Cloud Day"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Goals for the week

This week had two halves: the data layer in the first half and availability in the second. Tuesday was different from a normal study day because I spent it at the AWS Cloud and AI Day Hanoi 2026 watch party.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 28/09 | Read about RDS engines, Multi-AZ failover, read replicas, backups and maintenance windows. | 28/09/2026 | 28/09/2026 | <https://docs.aws.amazon.com/rds/> |
| Tue 29/09 | Attended the Cloud and AI Day watch party all day; took notes on agentic AI, data modernisation and the customer case studies. Reviewed DynamoDB keys and capacity modes in the evening. | 29/09/2026 | 29/09/2026 | <https://aws.amazon.com/vi/events/cloud-day-hanoi/> |
| Wed 30/09 | Studied ElastiCache with Redis and Memcached; compared cache-aside and write-through, and listed the cases where a cache is not worth it. | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/elasticache/> |
| Thu 01/10 | Studied ALB and NLB, target groups, health checks, Auto Scaling groups and scaling policies. | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/> |
| Fri 02/10 | Built a three-tier lab with an ALB, an Auto Scaling group and RDS MySQL Multi-AZ; ran a small load test and watched the target health change. | 02/10/2026 | 02/10/2026 | <https://docs.aws.amazon.com/autoscaling/> |

### Results

- Multi-AZ and read replicas solve different problems: one is failover, the other is read capacity.
- DynamoDB design is easier once I write the access pattern before the table.
- The Cloud Day keynote connected the services I was studying to real architecture decisions.
- A cache without an invalidation plan just moves stale data somewhere else.

### Notes for next week

Next week is DNS and CloudFront. The team also starts discussing the workshop topic, so I want to keep my notes short enough to compare options.
