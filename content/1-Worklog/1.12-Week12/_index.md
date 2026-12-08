---
title: "Week 12 Worklog"
date: 2026-12-06
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Continue building the detection workers of the AWS Phishing Detection Engine.
* Build the first version of the Scoring Engine logic: a Trust Score from 0 to 100 with clear reasons.
* Connect the workers with the external reputation sources and store the results in DynamoDB.
* Attend the AWS re:Invent 2026 Watch & Build Party and practice Kiro and AI-SDLC.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Review the architecture and the open tasks of the detection workers. <br> - Continue developing the detection workers (AWS Lambda) that read scan jobs from the SQS queues.| 30/11/2026 | 30/11/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 3   | - Connect the workers to the external reputation sources: VirusTotal, Google Safe Browsing, URLhaus, and MalwareBazaar. <br> - Keep the third-party API keys in AWS Systems Manager Parameter Store instead of the code.| 01/12/2026 | 01/12/2026 |<https://github.com/thgdoge/AWS-Phishing-Detection>|
| 4   | - Store scan jobs and results in DynamoDB and add a result cache with TTL. <br> - Handle errors and timeouts when an external source does not respond. | 02/12/2026 | 02/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 5   | - Build the first version of the scoring logic that combines local analysis with reputation results into a Trust Score from 0 to 100. <br> - Return clear reasons and a confidence level together with each score.  | 03/12/2026 | 03/12/2026 |<https://github.com/thgdoge/AWS-Phishing-Detection> |
| 6   | - Write test cases for safe, suspicious, and known malicious samples and fix the bugs found. <br> - Summarize the week's progress and notes.  | 04/12/2026 | 04/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 7   | - Attend the AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City at Bitexco Financial Tower (09:00 – 12:00). <br> - Watch the recap of the Kiro session, listen to the talk on Kiro and AI-SDLC, and join the 90-minute mini-hackathon to build a fullstack app with Kiro. | 05/12/2026 | 05/12/2026 | <https://luma.com/2ji5zv18> |


### Week 12 Achievements:

* Continue to build the detection workers and connect them with the external reputation sources.
* Store scan jobs and cached results in DynamoDB and keep the API keys out of the code.
* Build the first version of the Trust Score with reasons and a confidence level. 
* Get hands-on experience with Kiro and understand the idea of AI-SDLC.
* Meet and exchange ideas with the AWS community in Ho Chi Minh City.
