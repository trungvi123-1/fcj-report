---
title: "Week 2 – Drawing the network first"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Goals for the week

I wanted to stop treating VPC as a list of components and see it as a diagram: traffic comes in, a route decides where it goes, and a rule decides whether it is allowed. After that, the week moved to S3 and ended with the Buildrathon Kickoff on Saturday.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 21/09 | Split a VPC into CIDR blocks, subnets and route tables on paper first; then checked the same layout in the console. | 21/09/2026 | 21/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/> |
| Tue 22/09 | Compared NAT Gateway with NAT Instance, allocated an Elastic IP, and wrote down where NACLs and security groups sit in the path. | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nacl.html> |
| Wed 23/09 | Built a two-AZ VPC with public and private subnets, an Internet Gateway, a NAT Gateway and custom route tables; tested outbound access from a private instance. | 23/09/2026 | 23/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html> |
| Thu 24/09 | Studied S3 storage classes, bucket naming, versioning, Object Lock and lifecycle rules. | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/s3/> |
| Fri 25/09 | Hosted a static site on S3, wrote the bucket policy, configured CORS and added a lifecycle rule for old versions. | 25/09/2026 | 25/09/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html> |
| Sat 26/09 | Attended the Buildrathon Kickoff (FCAJ × CMC Global): Buildathon rules, a career talkshow and a hands-on AI agent challenge with prompt engineering, RAG and Knowledge Bases. | 26/09/2026 | 26/09/2026 | - |

### Results

- The VPC diagram finally matched the console: I could trace a packet from a private instance to the Internet and back.
- NAT Gateway is convenient but billed by the hour, a detail I noted before leaving the lab running.
- The S3 lab produced a working static page; the bucket still stayed private except for the policy I wrote.
- The Buildrathon gave me my first hands-on contact with RAG and Knowledge Bases.

### Notes for next week

Next week is databases and load balancing. I want to keep a small comparison table between Multi-AZ and read replicas.
