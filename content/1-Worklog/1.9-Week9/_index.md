---
title: "Week 9 – The week Bedrock said no"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Goals for the week

Find a working AI service for the workshop, test it with real images, draw the architecture and update the proposal.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 09/11 | Followed up on the Bedrock quota request and reviewed which parts of the proposal depended on it. | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/servicequotas/> |
| Tue 10/11 | Tried Rekognition in the console. `DetectModerationLabels` gave Alcohol at about 99.3% for a beer image and Violence at about 97.2% for a wooden toy gun — a false positive worth noting. `DetectLabels` worked normally on other photos. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/rekognition/> |
| Wed 11/11 | Drew the ImageGuard architecture in draw.io using the official AWS icons: upload, S3 event, Lambda, Rekognition, DynamoDB and SNS. | 11/11/2026 | 11/11/2026 | <https://aws.amazon.com/architecture/icons/> |
| Thu 12/11 | Updated the proposal to v2.0, replaced Bedrock with Rekognition and adjusted the cost and risk sections. | 12/11/2026 | 12/11/2026 | - |
| Fri 13/11 | Finalised the diagram and v2.0 with the team; agreed on the tasks for the build week. | 13/11/2026 | 13/11/2026 | - |

### Results

- Rekognition can carry the AI step without training a model.
- The toy-gun result showed why a confidence threshold and a human review path matter.
- Drawing the architecture exposed one missing branch in the retry path before we built anything.
- The proposal moved from "an idea with Bedrock" to a design the team could actually deploy.

### Notes for next week

Build week. I want to capture screenshots while configuring each service, not after, because the documentation will need them.
