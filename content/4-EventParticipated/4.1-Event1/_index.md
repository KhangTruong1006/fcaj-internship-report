---
title: "Event 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: “FCAJ Community Day 31/10”

### Event Objectives

- AWS Roadmap for beginners
- Share approaches to integrating AI tools into software development workflows.
- Present practical lessons from an internship project that used AWS services to build and operate an online multiplayer game.
- Help participants understand the benefits, limitations, and trade-offs involved in choosing cloud services and designing application architectures.

### Speakers

- **Thinh Nguyen** – STYUL Solutions
- **Henry Duc Bui** – CloudThinker - Head of Engineering
- **Hung Tran** – NAB
- **Dao Luong** – FCAJ
- **Khang Duong** – FCAJ
- **Tuan Tran** – FCAJ - FPTU Backend Developer
### Key Highlights

#### AWS Learning Resources for Beginners

Introduce several resources that help beginners learn AWS and gain practical experience:

- **AWS Skill Builder** provides structured learning content, courses, and learning plans for different AWS topics.
- **AWS Study Group** gives learners an opportunity to study together, discuss technical topics, and support one another.
- **AWS Builder Center** provides a community space where builders can learn, share their work, and connect with other developers.
- **Cloud Quest** offers a game-based learning experience that helps users practise AWS concepts through interactive challenges.
- Hands-on labs and learning paths allow learners to apply theoretical knowledge instead of relying only on reading or watching lessons.


#### Learning from Building a Software Factory

- **Brainstorming and planning:** using AI to explore ideas, clarify requirements, and break work into smaller tasks.
- **Coding:** using AI assistants to help implement features and understand unfamiliar code.
- **Code review:** using AI to identify potential issues and suggest improvements before a pull request is merged.
- **Testing:** using AI to help create end-to-end tests and review test results.

Some practical lessons:

- Give AI clear context and well-defined tasks. Open-ended prompts can produce results that are difficult to verify or integrate.
- Keep project instructions and shared context in a central location, such as a control folder or an `agent.md` file, so AI tools can follow consistent conventions.
- Keep human developers responsible for reviewing AI-generated changes. AI output should be treated as assistance rather than automatically trusted code.
- Use small pull requests to make changes easier to review, test, and debug.
- Support automated testing with evidence such as screenshots or videos, particularly for end-to-end tests.


#### Three Months of Internship at First Cloud Journey

**Game design and matchmaking**

- Players were matched using an ELO rating system, with a maximum rating difference of 20 points.
- Each turn had a 30-second time limit.
- A player could make one move per turn.

**AWS architecture and services**

The project used several AWS services to support the game backend and web application:

- **AWS Lambda** handled backend application logic.
- **Amazon API Gateway** exposed HTTP APIs and WebSocket communication between the client and backend.
- **Amazon DynamoDB** stored application and game data.
- **Amazon Cognito** supported user authentication and identity management.
- **Amazon SQS** provided message queuing for asynchronous processing.
- **Amazon EventBridge** supported event-driven and scheduled tasks.
- **AWS Amplify** supported the web application and its deployment workflow.

**Choosing DynamoDB and ElastiCache during development**

The speaker explained that DynamoDB was sufficient for the project's turn-based gameplay requirements. Since players act in discrete turns, the game did not require the same continuous, extremely low-latency access pattern as some real-time applications. ElastiCache may be more useful for workloads that need frequent access to temporary or frequently requested data, but adding a cache also introduces extra complexity and cost. The choice should therefore depend on the application's access patterns rather than simply adding more services.

**Mistakes and lessons learned**

The project also revealed several implementation issues and useful lessons:

- Frequent polling of SQS caused a very high number of requests, reaching approximately 863,000 requests. The experience showed the importance of choosing an appropriate event-driven design instead of polling too frequently.
- EventBridge can be used for scheduled checks and handling inactive matches, reducing the need for continuous polling.
- Lambda functions should use separate IAM roles with only the permissions each function needs. This follows the principle of least privilege and reduces unnecessary access.
- Sensitive values and application configuration should be managed with appropriate services such as Systems Manager Parameter Store, AWS Secrets Manager, and AWS Key Management Service (KMS), rather than being embedded directly in source code.
- Lambda versions and aliases help manage deployments and control which version is used by an environment.
- Developers should check runtime compatibility when configuring or updating Lambda functions and their dependencies.
- Infrastructure as Code (IaC) makes cloud resources easier to reproduce and maintain. The speaker introduced AWS CDK and AWS CloudFormation as tools for defining infrastructure through code or templates.

### Key Takeaways

1. **Use structured learning resources.** AWS Skill Builder, Cloud Quest, and community learning groups provide a practical starting point for developing cloud skills.
2. **Treat AI as a development assistant.** AI can support planning, coding, reviewing, and testing, but developers must provide context and verify its output.
3. **Choose AWS services based on actual requirements.** A project should use services that match its workload and access patterns instead of adopting additional services without a clear need.
4. **Design for both synchronous and asynchronous work.** Selecting the right communication pattern can improve responsiveness and reduce unnecessary requests.
5. **Apply security and maintainability practices early.** Least-privilege IAM roles, secure configuration management, versioning, and IaC make systems safer and easier to maintain.
6. **Measure and learn from mistakes.** Unexpected request volumes and infrastructure bottlenecks can reveal weaknesses in an architecture and guide future improvements.

### Applying to Work

The presentations offered ideas that can be applied to my team multiplayer web-based game project. The discussion about choosing services based on workload is particularly relevant when deciding how to use DynamoDB, lambda, and other suitable services. It is important to understand the game's communication patterns before introducing another service, because additional components can increase both operational complexity and cost.

### Event Experience

The event was useful because it combined introductory learning resources with practical experiences from software engineering and cloud development. The speakers did not focus only on explaining AWS services; they also shared implementation decisions, mistakes, and lessons learned from real projects. This made the presentations easier to connect with the challenges encountered when developing and deploying an application.

#### Some event photos
 ![1](/images/4-Events/4.1-Event_1/1.jpg)
 
 ![2](/images/4-Events/4.1-Event_1/2.jpg)