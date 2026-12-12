---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Focus of the week

Infrastructure as Code with CloudFormation and SAM, the first version of the personal report website, an attempt to use Amazon Bedrock for the workshop, and publishing the team's three technical blog posts.

### Daily log

| Day | Work done | Start | Finished | Reference |
| --- | --- | --- | --- | --- |
| Mon 02/11 | Studied CloudFormation: the YAML/JSON template structure, parameters, resources, outputs and stacks. | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue 03/11 | Studied SAM: the `AWS::Serverless::Function` resource and the `sam build` / `sam deploy` workflow. | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed 04/11 | Set up the personal report website from the fcj-workshop template: configured both languages, filled in the student information and ran the site locally with Hugo. | 04/11/2026 | 04/11/2026 | <https://github.com/thienluhoan/fcj-workshop-template> |
| Thu 05/11 | Tried Amazon Nova Lite on Bedrock for the workshop; my service quota was 0 and the increase request was denied, so the team had to look for another AI service. | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| Fri 06/11 | Finished and published the team's three technical blog posts on the AWS Study Group VN Facebook group: Bedrock AgentCore, vector stores for Knowledge Bases, and the 1 MB payload limit for Lambda/SQS/EventBridge. | 06/11/2026 | 06/11/2026 | <https://www.facebook.com/groups/awsstudygroupfcj/> |

### What I got out of it

- Reading a CloudFormation template is easy; understanding that a stack is the unit of change and rollback is the actual lesson.
- SAM is a thin, readable layer over CloudFormation specifically for serverless resources.
- A service quota can block an entire architecture decision — checking quotas early is cheaper than discovering them mid-build.
- The Hugo site needs its own review loop: bilingual content, image paths and menu order are easy to get wrong once the material grows.

### Carried into next week

The three blogs were published and the report skeleton was running; next week was about replacing Bedrock and completing the proposal.
