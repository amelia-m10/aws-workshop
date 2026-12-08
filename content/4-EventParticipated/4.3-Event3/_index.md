---
title: "Event 3"
date: 2026-12-05
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City”

### Event Objectives

The AWS re:Invent 2026 Watch & Build Party was a half-day community event held from 09:00 to 12:00 on Saturday, December 5, 2026, on the 26th floor of the Bitexco Financial Tower in Ho Chi Minh City. It was organized by AWS Student Builder Group HUFLIT and was open to everyone who likes technology, with a special focus on beginners. According to the event page, around 120 people joined.

The event had two parts. The first was a watch party that recapped the Kiro session from AWS re:Invent 2026. The second was a hands-on mini-hackathon where participants used Kiro to build a fullstack application. The main topics were Kiro, AI-SDLC (using AI across the software development lifecycle), and building a working application in a short time with AI assistance.

### Key Highlights

#### Watch Party: Kiro at AWS re:Invent 2026

The event opened with a quick recap of the Kiro session at AWS re:Invent 2026. This gave useful context on where AWS is heading with AI-assisted software development before we started building ourselves.

#### Kiro and AI-SDLC

The featured talk introduced AI-SDLC, the idea of using AI in every stage of building software: requirements, design, implementation, and testing, not only code completion. Kiro was the tool used to practice this approach. This changed how I picture an AI coding tool. It is not only an autocomplete assistant but a partner that can follow a development process from an idea to working code.

#### Build Time: Mini-Hackathon with Kiro

After the Build Fullstack App challenge was announced, participants had 90 minutes to build their own application with Kiro. The time limit forced everyone to keep the scope small, describe the requirements clearly, and iterate quickly.

#### Lucky Spin, Awards and Community

The event closed with a Lucky Spin, the awards ceremony, and time to talk with other participants. Seeing how other people approached the same challenge was one of the most useful parts of the morning.

### Key Takeaways

#### Technical Perspective

- AI-SDLC applies AI to the whole development lifecycle, so the quality of the requirements and the design matters as much as the code.
- A fullstack application can be built in a short time when the goal is clear and the AI tool is guided step by step.
- AI-generated code still has to be read, tested, and understood by the developer.

#### Working Mindset

The most important lesson was that a clear description of the problem leads to better results with an AI tool. A vague prompt gives vague code. Before building, it helps to ask:

- What should the application do?
- Who will use it?
- What are the main features and the main data?
- What is the smallest version that works?

With clear answers to these questions, Kiro and similar tools become much more useful.

#### Practical Perspective

Preparation made a real difference. Participants were asked to bring a laptop, install Kiro and sign in beforehand, and have a GitHub account ready. Those who were prepared could start building as soon as the challenge was announced instead of spending time on setup.

### Applying to My FCAJ Project

The ideas from this event can be applied to my FCAJ project, the AWS Phishing Detection Engine. It is a serverless system that gives a link, an email, or a file a Trust Score from 0 to 100 together with clear reasons. I work on the detection workers and the Scoring Engine.

- **Requirements first**: I can write the requirements of the Scoring Engine clearly before coding, for example which signals are combined, how the score is calculated, and how the confidence level is reported. This follows the same spec-first habit practiced in AI-SDLC.
- **Breaking work into small tasks**: the detection workers (AWS Lambda functions behind Amazon SQS) are small, separate units. This makes them a good fit for building and testing one at a time with an AI tool.
- **Testing**: an AI tool can help generate test cases for the scoring rules, such as safe links, suspicious links, and known malicious samples. I still need to review the results myself.
- **Security stays with me**: the project handles suspicious links and files, so least-privilege IAM roles, protection against SSRF, and keeping API keys outside the code (AWS Systems Manager Parameter Store) cannot be left to generated code. I will review every AI suggestion against these rules, and I will not put secrets in prompts.

### Event Experience

#### Learning by Building

Unlike a normal talk-only event, this one asked us to build something in the same morning. Using Kiro on a real challenge taught me more about AI-assisted development than only listening to a presentation would have.

#### A Friendly Space for Beginners

The event was open to beginners, and the atmosphere reflected that. Participants with different levels of experience worked side by side, asked each other questions, and shared what worked.

#### Connecting with the Community

Meeting students and developers from the AWS community in Ho Chi Minh City was a good chance to exchange ideas, see different approaches to the same problem, and learn from each other.

#### Lessons learned

AI tools speed up building, but they do not replace understanding. The result is only as good as the requirements I give and the review I do afterwards. I want to bring this habit of clear requirements, small steps, and careful review into my FCAJ project.

#### Some event photos

![alt text](5c1ec8d0-a761-4cf5-82ff-554ac4a32ba5.jpg)
![alt text](a57237e3-f423-4238-be2a-6168069483d0.jpg)
![alt text](061b3a36-9e41-4b52-b706-ebd1d075e8a8.jpg)
![alt text](ae6640a7-c11a-4be3-b2df-fdb021ca9a03.jpg)
![alt text](387dd896-38ab-43e8-94c4-eb868ae912d7.jpg)

> Overall, the event showed me that building with AI is a skill of its own: define the problem clearly, work in small steps, and always review the result.
