---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Focus of the week

Finding a replacement for Bedrock, evaluating Amazon Rekognition hands-on, drawing the architecture and moving the proposal to v2.0.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 09/11 | Followed up on the Bedrock quota request and reviewed the notes collected so far to see which parts of the design depended on it. | 09/11/2026 | 09/11/2026 | - |
| Tue 10/11 | Tried Rekognition in the console: `DetectModerationLabels` returned Alcohol at about 99.3% for a beer image, and Violence at about 97.2% for a wooden toy gun — a clear false positive; also tried `DetectLabels` on normal photos. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/rekognition/> |
| Wed 11/11 | Drew the ImageGuard architecture in draw.io with the official AWS Architecture Icons, from the upload path to the DynamoDB result and the SNS alert. | 11/11/2026 | 11/11/2026 | <https://aws.amazon.com/architecture/icons/> |
| Thu 12/11 | Updated the proposal to v2.0, replacing the Bedrock step with Amazon Rekognition and adjusting the cost estimate and risks. | 12/11/2026 | 12/11/2026 | - |
| Fri 13/11 | Finalised the diagram and Proposal v2.0 with the team and aligned the remaining tasks for the build week. | 13/11/2026 | 13/11/2026 | - |

### What I got out of it

- Pre-built moderation APIs return confidence scores, not verdicts; a production system still needs thresholds and a review policy.
- The toy-gun false positive was the most useful test of the week — it shows why a "block on any label" rule would be too aggressive.
- An architecture diagram is a design tool, not decoration: drawing it exposed a missing piece in the retry path.
- Having a fallback matters: a service quota blocked one design, and Rekognition kept the project moving.

### Carried into next week

Proposal v2.0 was agreed; next week was the ImageGuard build and the bilingual workshop documentation.
