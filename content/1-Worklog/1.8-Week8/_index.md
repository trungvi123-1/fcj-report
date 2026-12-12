---
title: "Week 8 – From clicking to code"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Goals for the week

Learn how to describe infrastructure as code, get the personal report site running, test Bedrock for the workshop and publish the team's three technical blog posts.

### Work log

| Day | What I did | Start | Done | References |
| --- | --- | --- | --- | --- |
| Mon 02/11 | Studied CloudFormation templates, parameters, resources, outputs and stacks; compared a stack with a folder of manually created resources. | 02/11/2026 | 02/11/2026 | <https://docs.aws.amazon.com/cloudformation/> |
| Tue 03/11 | Studied the SAM `AWS::Serverless::Function` resource and the `sam build` / `sam deploy` workflow. | 03/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/serverless-application-model/> |
| Wed 04/11 | Set up the report site from the fcj-workshop template, configured both languages, filled in the student information and ran it locally. | 04/11/2026 | 04/11/2026 | <https://github.com/thienluhoan/fcj-workshop-template> |
| Thu 05/11 | Tried Amazon Nova Lite on Bedrock for the workshop. My service quota was 0 and the increase request was denied, so I started looking for an alternative. | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| Fri 06/11 | Finished and published the three team blogs on the AWS Study Group VN Facebook group: Bedrock AgentCore, vector stores for Knowledge Bases and the 1 MB payload limit for Lambda/SQS/EventBridge. | 06/11/2026 | 06/11/2026 | <https://www.facebook.com/groups/awsstudygroupfcj/> |

### Results

- A CloudFormation stack is the unit of change and rollback, not just a template file.
- SAM is a readable layer over CloudFormation for serverless resources.
- Service quotas can change an architecture decision; checking them early is cheaper.
- The report site was running in both languages, and the three blogs were published with the team.

### Notes for next week

The Bedrock quota is the main blocker. Next week I need to test another AI service and update the proposal.
