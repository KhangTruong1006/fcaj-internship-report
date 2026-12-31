---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---


# Summary Report: “AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City”

### Event Objectives

- Introduce Kiro and its development capabilities, including how it can support developers throughout the software development process.
- Explain the idea of an AI-driven development lifecycle and how AI can assist with planning, implementation, and iteration.
- Demonstrate how Kiro can work with project folders, tools, and integrations such as Model Context Protocol (MCP).

### Speakers

- **Tinh** – AWS Community Builder

### Key Highlights

#### Introduction to Kiro and AI-Assisted Development

The first session focused on Kiro introduction as an AI development environment that supports different models, including models from Anthropic, OpenAI, and Amazon. This gives developers flexibility when selecting a model for a task.

The speaker also introduced the concept of an AI-driven development lifecycle (AI-DLC). Traditional software development commonly involves planning, requirements analysis, design, implementation, testing, deployment, and maintenance. AI-assisted development can support several of these stages by helping developers clarify requirements, propose implementation plans, generate code, and review results.

The workflow described during the presentation was iterative:

1. The developer provides a task or requirement.
2. The AI proposes a plan or set of tasks.
3. The developer reviews and approves the proposal, or provides corrections.
4. The AI continues with the approved work.
5. The developer reviews the result and gives further feedback until the expected outcome is achieved.

#### Models, Tools, and MCP Integrations

The presentation distinguished between an AI model and the environment surrounding it. A model provides the reasoning capability, but it needs suitable tools and context to perform practical tasks. The speaker compared this to a brain that requires other resources to complete a job.

Kiro can help configure integrations through conversation. For example, a user can ask how to connect a service such as Figma through MCP. Kiro can then explain the available approaches and guide the user through the setup.

The speaker also demonstrated the settings area where users can manage tools and integrations. The main lesson was that the usefulness of an AI assistant depends not only on the selected model, but also on the tools, instructions, and project context available to it.ion  

#### Switching Models and Development Tools

The presentation highlighted the flexibility to change the model or coding tool used during a project. If one model or service reaches its usage limit, developers may be able to switch to another supported option while continuing their work.

This is useful when working with a limited credit allocation. Developers can reserve more capable or expensive models for tasks that require deeper reasoning and use other available models or local tools for simpler work. The choice should be based on the complexity of the task, output quality, and available resources.

#### Kiro Agent and Parallel Sessions

A major part of the session focused on the Kiro agent, described as a personal digital assistant that can coordinate work across multiple sessions.

Instead of handling every task in one long conversation, the agent can create separate sessions for different activities. For example, it may assign research, implementation, or documentation work to separate sessions and then report progress through the main agent.

This approach can help keep tasks independent and reduce unnecessary context in the main conversation. A research task does not always need the full history of an implementation discussion, so separating the work can make the process more focused and potentially reduce repeated context usage.

The speaker compared the agent to a project manager: the user gives instructions to the main agent, which coordinates smaller tasks and reports their results. The user can continue assigning work without having to manage every individual session manually.

The presentation also introduced the agent's memory and learning features. Users can record lessons and review what the agent has learned from previous work. These lessons can help the agent follow preferred approaches in later tasks. However, stored lessons should still be reviewed because incorrect or outdated information could affect future results.


#### Workspace and Permission Modes

The speaker demonstrated how the selected workspace determines the project context available to the AI. Users should make sure that Kiro is working in the intended folder so that it can access the correct files and understand the project structure.

The session also mentioned different interaction or permission modes, including normal, read-only, and YOLO modes. These modes affect how much freedom the AI has to make changes or execute actions. Developers should select a mode appropriate to the task and remain careful when granting an agent permission to modify files or run commands.
  

### Key Takeaways

1. **Use AI throughout the development lifecycle.** AI can support planning, implementation, and review, not only code generation.
2. **Keep humans involved in decisions.** Reviewing plans and approving important changes helps ensure that the result matches the actual requirements.
3. **Provide the AI with the right context and tools.** A suitable workspace, clear instructions, and MCP integrations can make an AI assistant more effective.
4. **Separate independent tasks when appropriate.** Multiple focused sessions can reduce unnecessary context and allow research, coding, and documentation work to progress in parallel.
5. **Review agent memory and lessons.** Reusable project knowledge can improve consistency, but it should be checked for accuracy.
6. **Manage AI credits deliberately.** Limited resources encourage developers to select models and allocate reasoning effort according to task complexity.
7. **Create complete project artifacts.** Source code, deployment configuration, and documentation make a project easier to reproduce, evaluate, and maintain.
8. **Build for a real user problem.** A practical application should address a clear need rather than being created only to demonstrate a tool.

### Event Experience

The event was valuable because it moved from an introduction to Kiro into a practical building activity. The demonstrations helped explain how an AI agent can coordinate tasks, work with project context, and use separate sessions instead of relying on one long conversation.

The mini hackathon also showed that AI-assisted development still requires planning and resource management. Even when a tool can generate code quickly, developers must decide what to build, provide clear requirements, review the output, and manage the available credits. The emphasis on GitHub repositories and public project posts also encouraged participants to turn experimentation into work that others can inspect and learn from.

#### Some event photos
 ![1](/images/4-Events/4.2-Event_2/1.jpg)
 
 ![2](/images/4-Events/4.2-Event_2/2.jpg)

 ![3](/images/4-Events/4.2-Event_2/2.jpg)
