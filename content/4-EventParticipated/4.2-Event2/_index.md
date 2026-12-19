---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: “First Cloud AI Journey: Weekly Meet Up 24/10”

### Event Objectives

- Share architecture and practical experience in building a Vietnamese Voice AI contact center on AWS.
- Guide centralized resource management and sharing across multiple accounts using AWS Resource Access Manager (RAM).
- Introduce automated security testing solutions (Security Agent) and integrating security into CI/CD pipelines.
- Explore building and operating AI Agents with Amazon Bedrock AgentCore and AI-assisted development with Kiro Crew.

### Speakers

- **Kiet Tran** - Revve AI
- **Long Huynh** - Styl Solution
- **Thinh Nguyen** - Styl Solution
- **Xuan An** - Leader, AWS Student Builder Group HCMUTE
- **Khoa Kieu** - Tech Lead, ACB
- **Nghi Danh** - AWS Community Builder

### Key Highlights

#### Session 1: Hear, Think, Speak - Building a Vietnamese voice-AI contact center on AWS (Kiet Tran)

- Voice AI architecture for automating candidate screening and interview workflows.
- Exploring system optimization solutions to reduce response latency to around 1.8 seconds, maintaining natural and seamless conversations.
- AI conducting live phone calls in Vietnamese to pre-screen candidates for Cloud Engineer roles.
- Analyzing challenges in speech recognition and maintaining accuracy when users communicate in noisy environments.
- Discussing deployment, maintenance, and resource optimization costs when operating a Voice AI system in production.

#### Session 2: AWS Resource Access Manager (Long Huynh)

- Learning how to securely share infrastructure resources across accounts within the same AWS Organization using AWS Resource Access Manager (RAM).
- Exploring solutions to share VPCs and subnets across multiple accounts, enabling centralized management and reducing duplicate network infrastructure deployments.
- Understanding how to combine IAM Policies and Service Control Policies (SCP) for granular permissions while setting maximum permission boundaries for member accounts.
- Clarifying best practices for access control, monitoring resource sharing activities, and auditing when deploying AWS RAM.

#### Session 3: AWS Pentest with AWS Continuum / Security Agent (Thinh Nguyen)

- Introducing solutions for scanning Terraform source code to detect potentially insecure infrastructure configurations early in the development phase.
- Learning how to integrate security scanning tools directly into CI/CD pipelines to automatically detect and flag issues before merging code.
- Exploring how Security Agent operates.
- Scope of using Security Agent in SIT and UAT environments.
- Configuring access permissions via IAM and connecting Security Agent to internal infrastructure using VPN or Internal Tunnel.

#### Session 4: Amazon Bedrock AgentCore (Xuan An)

- Exploring the core components for building, deploying, and operating AI Agents on AWS with **Amazon Bedrock AgentCore**.
- **AgentCore Runtime**: Understanding the serverless execution environment for AI Agents along with supporting tools, and how MicroVMs on Amazon EC2 Spot Instances optimize resources and operational costs.
- Memory management system: Short-term Memory and Long-term Memory.

#### Session 5: Kiro Crew (Khoa Kieu & Nghi Danh)

- Introducing Kiro Crew within the AWS AI ecosystem.
- How to use Kiro for daily coding tasks and combine it with specialized versions or configurations to handle complex workflows.
- Kiro Crew's ability to remember context and improve across working sessions.
- User approval mechanisms before executing critical operations on live infrastructure.
- Extending capabilities through Apps and Skills.

### Key Takeaways

#### Applying AI to Real-World Problems

- Understanding how Voice AI can automate interview processes and interact with users in natural language.
- Learning how to use AI Security Agents to simulate user behavior, automate penetration testing, and uncover security vulnerabilities.
- Recognizing the potential of AI Agents in assisting with coding, code reviews, and automating engineering tasks.

#### System Design and Performance Optimization

- Understanding the importance of choosing the right architecture when building AI systems.
- Recognizing the impact of response latency on conversational experience and how to optimize systems for natural interactions.
- Learning the role of Serverless architecture and MicroVMs in deploying AI Agents with flexible scalability.
- Balancing processing performance, scalability, and operational costs.

#### Centralized AWS Resource Management and Sharing

- Understanding how to use AWS Organizations to structure and manage multiple accounts within an organization.
- Leveraging AWS Resource Access Manager (RAM) to share resources across accounts.
- Recognizing the benefits of sharing VPCs and subnets to centralize network management and avoid resource duplication.
- Distinguishing the roles of IAM Policies and Service Control Policies (SCP) in granting permissions and setting access boundaries.

#### Integrating Security Throughout the Development Lifecycle

- Adopting a Shift-left Security mindset by introducing security checks early in the software development lifecycle.
- Understanding how to scan Terraform code to detect insecure infrastructure configurations.
- Exploring how to integrate security tools into GitHub/GitLab Pull Requests and CI/CD pipelines.
- Recognizing the necessity of isolating SIT, UAT, and Production environments when running automated penetration tests.

#### Building and Managing AI Agents

- Exploring the Amazon Bedrock AgentCore ecosystem and the role of Agent Runtime in executing AI Agents.
- Distinguishing between Short-term Memory and Long-term Memory for managing context and retaining information across multiple sessions.
- Understanding how Memory enables AI Agents to record information and leverage experience from previous sessions.
- Exploring Kiro and its extensibility through Skills to support tasks such as coding, Code Review, and infrastructure checks.

### Applying to Work

- **Software Development**: Use AI to assist with coding, Code Review, requirements analysis, and automating repetitive tasks.
- **System Design**: Choose appropriate architectures and optimize performance, scalability, and AWS costs.
- **AWS Management**: Apply AWS Organizations, RAM, and IAM to manage resources and permissions effectively.
- **Security**: Integrate security checks into CI/CD, detect vulnerabilities early, and test thoroughly before deploying to Production.
- **AI Agent Adoption**: Leverage AgentCore and AI tools to build automated workflows capable of retaining context and executing tasks.
- **Risk Control**: Enforce least-privilege access, approval gates, and monitoring for automated actions.

### Event Experience

Attending the **“First Cloud AI Journey: Weekly Meet Up 24/10”** workshop was a valuable experience that broadened my knowledge and gave me a more practical perspective on applying Artificial Intelligence (AI) and AWS services in system development, security, and operations. Across the 5 sessions, I had the opportunity to explore new technologies, learn from the speakers' experiences, and see solutions being applied in enterprise environments. Notable highlights included:

#### Gaining Practical Knowledge

- Exploring 5 topics covering AI, AWS, security, and software development.
- Understanding how these technologies are applied in enterprise environments.
- Staying updated on technology trends and emerging solutions.

#### Learning from Speakers

- Listening to real-world implementation experiences.
- Understanding common technical challenges.
- Learning problem-solving approaches from industry experts.

#### Watching Live Demos

- Observing how Voice AI and AI Agents operate in action.
- Seeing automated security testing solutions in practice.
- Gaining a clearer understanding of technology applications through real-world scenarios.

#### Expanding Technical Mindset

- Gaining a clearer understanding of AI's role in software development.
- Recognizing the importance of security, performance, and operational costs.
- Seeing the necessity of combining AI with human oversight.

#### Networking and Connecting

- Meeting people who share similar interests in technology.
- Exchanging knowledge and sharing perspectives.
- Expanding learning and networking opportunities in the tech community.

#### Personal Development Direction

- Gaining motivation to research and experiment with new technologies.
- Proactively practicing with AWS services.
- Applying knowledge from the event to personal projects and real-world work.

#### Lessons Learned

- Effective AI adoption: AI can do more than answer questions—it can execute specific tasks, automate workflows, and boost productivity.
- System design mindset: Choose the right AWS architecture and services, balancing performance, scalability, and cost.
- Security first: Security must be integrated throughout the development lifecycle, from coding and testing to deployment and operations.
- Control and governance: Apply the Principle of Least Privilege, proper permission boundaries, and monitoring mechanisms to mitigate risks.
- Do not rely entirely on AI: AI is a tool to enhance efficiency, but humans must still review, evaluate, and make decisions on critical tasks.
- Continuous learning: Proactively stay updated on new technologies, practice hands-on, and evaluate their applicability to real projects.

#### Event Photos

![Session 1: Hear, Think, Speak – Building a Vietnamese voice-AI contact center on AWS](/images/4-EventParticipated/4.2-Event2/event2-voice-ai.jpg)

![Session 2: Multi-account resource sharing with AWS Resource Access Manager](/images/4-EventParticipated/4.2-Event2/event2-aws-ram.jpg)

![Session 5: Meet your Kiro Crew – All in One Your Companion](/images/4-EventParticipated/4.2-Event2/event2-kiro-crew.jpg)

![Checking in at Weekly Meet Up 24/10](/images/4-EventParticipated/4.2-Event2/event2-checkin.jpg)

> Overall, the event not only provided technical knowledge but also helped shift my mindset on application design, system modernization, and more effective cross-team collaboration.
