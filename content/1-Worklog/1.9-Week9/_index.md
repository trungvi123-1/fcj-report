---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 objectives

- Find an AI service to replace Amazon Bedrock for the workshop.
- Try Amazon Rekognition, draw the architecture diagram and update the proposal to v2.0.

### Tasks carried out this week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | Follow up on the Bedrock quota request (denied); review all the notes collected so far. | 09/11/2026 | 09/11/2026 | - |
| Tue | Try Amazon Rekognition in the console: `DetectModerationLabels` on a beer image (Alcohol ~99.3%) and on a wooden toy gun (Violence ~97.2% — a false positive); also try `DetectLabels`. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/rekognition/> |
| Wed | Draw the ImageGuard architecture diagram in draw.io using the official AWS Architecture Icons. | 11/11/2026 | 11/11/2026 | <https://aws.amazon.com/architecture/icons/> |
| Thu | Update the proposal to v2.0, moving the AI step from Bedrock to Amazon Rekognition. | 12/11/2026 | 12/11/2026 | - |
| Fri | Finalize the architecture diagram and Proposal v2.0 (the team's shared version) and align with all members. | 13/11/2026 | 13/11/2026 | - |

### Week 9 results

- Confirmed Amazon Rekognition as a workable replacement for Bedrock.
- Produced the complete ImageGuard architecture diagram in draw.io and a Proposal v2.0 agreed by the team.
- Gained a better understanding of the strengths and limits of AWS pre-built content-moderation APIs.
