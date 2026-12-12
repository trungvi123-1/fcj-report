---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Focus of the week

DNS with Amazon Route 53 and content delivery with Amazon CloudFront, plus the first team conversation about what the final workshop should be.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 05/10 | Studied Route 53: domain registration, public and private hosted zones, A/AAAA/CNAME/Alias records, and the Simple, Weighted, Latency, Failover and Geolocation routing policies. | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue 06/10 | Studied CloudFront: edge locations, regional edge caches, distributions with S3 and HTTP origins, Origin Access Control, and certificates through ACM. | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed 07/10 | Looked at Lambda@Edge and CloudFront Functions, then at cache behaviours and compression as the levers for tuning delivery. | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu 08/10 | Consolidated the week: made a comparison table of the Route 53 routing policies and re-traced how one CloudFront request reaches an S3 origin through OAC. | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri 09/10 | Read the workshop requirements with the team and compared a few directions; image moderation stood out because Rekognition provides moderation and labelling without training a model, and the scope fits the time left. | 09/10/2026 | 09/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### What I got out of it

- Alias records and hosted zones are where Route 53 stops being "just DNS" and starts tying into AWS resources.
- OAC is what lets a bucket stay private while CloudFront still serves it — the detail that makes the static-site pattern secure.
- The difference between changing traffic at the DNS layer and caching it at the edge.
- Picking a workshop topic is mostly a scoping exercise: the team needs something small enough to finish and rich enough to demonstrate the services we studied.

### Carried into next week

The team shortlisted image moderation as the workshop direction; next week was the Security pillar and the first blog preparations.
