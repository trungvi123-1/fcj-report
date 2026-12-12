---
title: "Week 4 – DNS, CDN and the workshop question"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Goals for the week

I wanted to understand how a request finds the right place (Route 53) and how it gets there quickly (CloudFront). The second goal was less technical: start narrowing down what the team should build for the final workshop.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 05/10 | Studied Route 53 hosted zones, record types and the five routing policies, then compared them in a small table. | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/route53/> |
| Tue 06/10 | Studied CloudFront distributions, origins, Origin Access Control and ACM certificates. | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/cloudfront/> |
| Wed 07/10 | Looked at Lambda@Edge, CloudFront Functions, cache behaviours and compression. | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/lambda-at-the-edge.html> |
| Thu 08/10 | Re-traced a CloudFront request from the edge to a private S3 origin through OAC; wrote down the difference between OAC and a public bucket policy. | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |
| Fri 09/10 | Read the workshop requirements with the team and compared a few directions; image moderation looked promising because Rekognition already provides moderation and labels. | 09/10/2026 | 09/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### Results

- Alias records are the point where Route 53 starts behaving like part of AWS rather than plain DNS.
- OAC lets the bucket stay private while CloudFront still serves the content.
- The workshop discussion was mostly about scope: the team needs a topic that can be finished and demonstrated, not the biggest possible system.
- We left the meeting with image moderation as the leading idea.

### Notes for next week

Next week is the Security pillar. I want to connect it to the workshop idea early, because the proposal will need an IAM and data-protection story.
