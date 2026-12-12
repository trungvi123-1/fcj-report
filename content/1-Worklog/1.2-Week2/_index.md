---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Focus of the week

Two connected topics: the network layer with Amazon VPC and object storage with Amazon S3. The week also had an extracurricular highlight — the Buildrathon Kickoff on Saturday, my first contact with AI agent tooling and with the RAG concepts behind the team's later Bedrock blog.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 21/09 | Broke VPC down into IPv4 CIDR blocks, subnet sizing and the public/private subnet split; traced how an Internet Gateway and route tables make a subnet public. | 21/09/2026 | 21/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue 22/09 | Studied NAT Gateway versus NAT Instance, Elastic IP allocation, and where Network ACLs stop traffic compared with security groups. | 22/09/2026 | 22/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed 23/09 | Built a two-AZ VPC with public and private subnets, an Internet Gateway, a NAT Gateway and custom route tables; confirmed that a private EC2 instance could reach the Internet while staying unreachable from outside. | 23/09/2026 | 23/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu 24/09 | Studied S3: the object storage model, bucket naming rules, storage classes and when each one makes sense, plus versioning, Object Lock and lifecycle transitions. | 24/09/2026 | 24/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri 25/09 | Hosted a static website on S3; wrote the bucket policy, configured CORS for the assets and added a lifecycle rule for old versions. | 25/09/2026 | 25/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Sat 26/09 | Attended the Buildrathon Kickoff (FCAJ × CMC Global) at the AWS Vietnam office: Buildathon rules, a Cloud/AI career talkshow and a hands-on AI agent challenge covering prompt engineering, RAG and Knowledge Bases. | 26/09/2026 | 26/09/2026 | - |

### What I got out of it

- How a packet actually leaves a private subnet: route table → NAT Gateway → Internet Gateway, and why each piece is billed differently.
- The NACL/security-group distinction became concrete: stateless rules on the subnet boundary, stateful rules on the instance.
- S3 is more than a bucket: versioning, lifecycle rules and bucket policies are what make it usable in a real project.
- The Buildrathon gave me a first look at RAG and Knowledge Bases; that vocabulary later made the team's Bedrock blog topic much easier to follow.

### Carried into next week

The VPC and S3 labs were both completed; next week moved to the database layer and to high availability.
