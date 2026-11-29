---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 objectives

- Understand DNS management with Amazon Route 53 and content delivery with Amazon CloudFront.
- Start looking into the requirements and scope of the final workshop topic.

### Tasks carried out this week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | Study Route 53: domain registration, public/private hosted zones, A/AAAA/CNAME/Alias records and routing policies (Simple, Weighted, Latency, Failover, Geolocation). | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue | Study CloudFront: edge locations, regional edge caches, distributions with S3/HTTP origins, Origin Access Control (OAC) and SSL/TLS certificates via ACM. | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | Study Lambda@Edge and CloudFront Functions; learn how to tune caching behaviour and compression. | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | Review Route 53 and CloudFront; take notes comparing the routing policies and the role of OAC in protecting an S3 origin. | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri | Read the final workshop requirements with the team, discuss and sketch possible topics. | 09/10/2026 | In progress | <https://workshop-sample.awsfcaj.com/> |

### Week 4 results

- Understood how Route 53 routes DNS traffic for each policy and how CloudFront delivers content from edge locations.
- Understood how OAC keeps an S3 bucket private while still serving the site through CloudFront.
- Produced an initial list of topic ideas for the team workshop.
