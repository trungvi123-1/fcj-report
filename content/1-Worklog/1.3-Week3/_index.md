---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Focus of the week

This week covered the data layer — RDS, DynamoDB and ElastiCache — and the components that keep an application available, load balancing and Auto Scaling. Tuesday was also the AWS Cloud and AI Day Hanoi 2026 watch party at the AWS Vietnam office.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 28/09 | Studied Amazon RDS: the supported engines, Multi-AZ deployment and failover, read replicas, automated backups, snapshots and maintenance windows. | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue 29/09 | Spent the day at the Cloud and AI Day watch party, taking notes on agentic AI, data modernisation and the customer case studies; reviewed the DynamoDB notes in the evening — tables, partition and sort keys, GSIs/LSIs and capacity modes. | 29/09/2026 | 29/09/2026 | <https://cloudjourney.awsstudygroup.com/> <br> <https://aws.amazon.com/vi/events/cloud-day-hanoi/> |
| Wed 30/09 | Studied Amazon ElastiCache with Redis and Memcached: cache-aside versus write-through, invalidation and the cases where a cache actually pays off. | 30/09/2026 | 30/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu 01/10 | Studied ALB and NLB, target groups, health checks and routing rules, then Auto Scaling groups, launch templates and scaling policies. | 01/10/2026 | 01/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri 02/10 | Built a three-tier lab: an ALB in the public subnets, EC2 Auto Scaling in the private subnets and an RDS MySQL Multi-AZ instance; ran a small stress test and watched the scaling and failover behaviour. | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### What I got out of it

- Multi-AZ is about availability while a read replica is about read throughput — two different problems that are easy to mix up.
- DynamoDB design starts with the access pattern; choosing the partition and sort keys decides what queries are cheap later.
- The keynote at Cloud and AI Day connected the services I was studying to real architecture decisions: agentic AI and data modernisation were the two themes I noted most.
- A cache is not automatically an improvement — without an invalidation plan it only moves the staleness problem.

### Carried into next week

The three-tier lab was completed on Friday; next week moved to DNS, content delivery and the first discussion about the final workshop.
