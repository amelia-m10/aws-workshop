---
title: "Week 13 Worklog"
date: 2026-12-08
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### Week 13 Objectives:

* Write and upload the summary report of the AWS re:Invent 2026 Watch & Build Party.
* Fix the bugs found in the detection workers and test the Scoring Engine with different kinds of samples.
* Apply the spec-first habit from the event: write requirements and test cases before changing the code.
* Review the security of the project: SSRF protection, least-privilege IAM roles, and API keys kept outside the code.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Fix the bugs found in last week's tests of the detection workers. <br> - Check how the workers behave when a job fails or times out. | 07/12/2026 | 07/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 3   | - Write the summary report of the AWS re:Invent 2026 Watch & Build Party in English and Vietnamese. <br> - Upload the report to the worklog. | 08/12/2026 | 08/12/2026 | <https://luma.com/2ji5zv18> |
| 4   | - Write down the requirements and test cases for the scoring rules (signals, weights, and confidence level) before changing the code, following the spec-first habit from the event. | 09/12/2026 | 09/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 5   | - Test the Scoring Engine with safe links, suspicious links, and known malicious samples. <br> - Adjust the scoring rules based on the results. | 10/12/2026 | 10/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 6   | - Review the security of the project: SSRF protection, least-privilege IAM roles, and API keys kept outside the code. <br> - Update the project notes and summarize the week. | 11/12/2026 | 11/12/2026 | Project repository <br> <https://cloudjourney.awsfcaj.com/> |


### Week 13 Achievements:

* Finish and upload the event report in English and Vietnamese.
* Fix the bugs found in the detection workers and check how they handle failures and timeouts. 
* Write clearer requirements and test cases for the scoring rules before changing the code. 
* Test the Scoring Engine with different kinds of samples and adjust the rules. 
* Review the project security against the main risks and update the project notes. 
