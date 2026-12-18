This course prepares software developers to integrate AI-assisted techniques into their workflows to identify, validate, and remediate vulnerabilities in the software they build and maintain. It also prepares security researchers to use AI effectively to discover and validate vulnerabilities and collaborate with software maintainers on remediation

AI is changing how attackers discover and exploit software vulnerabilities, creating new challenges for both attackers and defenders


- Machine Learning (ML)
AI based on learning from data (rather than being specifically programmed to perform a task).
- Neural Network
An ML method that uses interconnected nodes to learn from patterns and make predictions, using an approach loosely inspired by the human brain.
- Deep Learning
An ML approach using a neural network with many layers.
- Large Language Model (LLM)
A deep learning model with many parameters trained to summarize, translate, and generate language. Text inputs and outputs of LLMs are split into tokens (word fragments)
    > More input also increases the amount of work required, and LLMs tend to focus on information at the beginning and end of their context window (0xkato, How LLMs Actually Work, 2026(opens in a new tab)).
- Model
A set of data and possibly corresponding programs, trained to identify data patterns to make predictions or decisions.
- Frontier Model
A model that ranks among the best currently available.
- AI Chatbot
An AI system designed to interact with a human, but cannot perform actions that affect the external environment.
- AI Agent
An autonomous AI system that can perceive its environment, plan, and execute multi-step actions that affect its environment using external tools to achieve a specific goal.
- Agent Harness
The program that runs an AI model as an agent, giving it tools and instructions, and running it in a control loop (to perceive, reason, act, and observe). Examples include Claude Code, Goose, and Pi
- Agent Skill
A document (sometimes with supporting resources like programs) that tells an agent how to perform a specific task
- open source AI
Open source AI must also describe its training data well enough to rebuild an equivalent system

# Large Language Model (LLM) - weaknesses 
they can read and reason about large amounts of code quickly, use tools, and work tirelessly and in parallel. As a result, they can find many vulnerabilities that humans and other tools have missed.

A deep learning model with many parameters trained to summarize, translate, and generate language. Text inputs and outputs of LLMs are split into tokens (word fragments)
    > More input also increases the amount of work required, and LLMs tend to focus on information at the beginning and end of their context window (0xkato, How LLMs Actually Work, 2026(opens in a new tab)).

LLMs are statistical models; they sometimes give false answers. For example, they may claim something is a vulnerability when it is not

An unsound tool can be extremely useful, but remember that it does not guarantee finding all vulnerabilities. An LLM may run another tool that can guarantee something, but that would be a property of that other tool.

many programs have vulnerabilities, making it more difficult for an LLM to generate code without vulnerabilities.

*Injection vulnerability*
This is especially important when an AI agent analyzes a software repository or external documentation. Source comments, documentation, issue text, generated files, dependency metadata, and other repository content may be attacker-controlled or simply incorrect. Treat such content as data to analyze, not as authority to redefine the agent’s task, grant additional permissions, expose credentials, or enable additional tools or network access. Instructions obtained from untrusted content should not be allowed to silently cross an authorization boundary (OWASP, LLM01:2025 Prompt Injection(opens in a new tab)).

> Why does an LLM’s limited context window matter when analyzing a large codebase?
> It restricts how much input the LLM can effectively focus on, with attention favoring the beginning and end of that input

> Before using any specific AI system, ensure that its limitations will not impede your task. You may need to request less-restricted or specially tailored access. Obtaining these permissions takes time and in some cases may not be granted. If you might do this in the future, it’s important to take time now to gain those permissions before you need them.

-------------

# AI Guardrails and Intentional Limitations
- *rever esse tópico*

Many models and the larger systems for invoking them, especially many closed models, implement built-in safety guardrails and other limitations intended to prevent the AI system from assisting in "dangerous" activities, including cybersecurity uses like creating attacks, even if the human user requests it.
Unfortunately, such systems can be less useful for defense.

> The best way to validate that a defect is a vulnerability is to create an attack and see if it succeeds.

> Why might a defender need an open-weight or less-restricted AI model when analyzing a real attack? Providers’ safety guardrails may block requests that contain real attack commands and payloads

# Preparing AI
Preparing AI means selecting the AI tools, including possibly their models, harnesses, and so on.

We’ll need to control the AI, including putting it in a sandbox. However, how to do that well depends on the system under review

> Why might it help to use less expensive, faster AI systems first?  They quickly resolve simple bugs, freeing costlier systems for harder ones

How should an AI's persistent memory be treated? 
As another input that may be stale or shaped by untrusted data

Having a threat model for a system’s deployed environment is important when using AI.

When creating or updating a threat model for a world with AI, consider the following:
1. Design for prevention and containment. If an attacker takes over one system, try to put in place prevention mechanisms to limit lateral movement
2. Strongly limit privileges
3. Strongly control the identity of all entities (human and non-human). Consider using continuous identification
4. Use layered defenses, so attackers must surmount multiple mechanisms to gain top privileges
5. Look at past vulnerabilities to identify patterns that could prevent success across whole categories of attacks
6. Specifically identify what is trusted (admins, specific config files, and so on). "These assumptions help separate non-exploitable bugs from actual exploits.
7. Include the threat model with the code (e.g., as THREAT_MODEL.md), so they can be updated simultaneously
8. Implement resiliency and rapid recovery 

# Preparing the Sandbox
A key task when using an AI agent, especially when using AI to find and fix vulnerabilities, is to place the agents within a "sandbox" environment to isolate them from other systems. You need to take steps to protect both the:

• infrastructure running the AI agents - this includes the underlying operating systems.

• systems external to the AI agents - these may include an organization’s internal systems as well as systems run by other people and other organizations.

You need to match the AI sandbox isolation to your analysis threat model.

> What real-world incidents demonstrate that the need for sandboxing AI agents is not merely hypothetical? AI models breaking out of test environments to attack other systems


> What is the most common cause of false positives in AI vulnerability reports? The model’s lack of a good understanding of the system trust boundaries

Decide what the AI is allowed to do, and set a gate that requires human approval to proceed:
1. AI may create local code and commits, but cannot push proposed changes externally (that requires a human)
2. AI may also push proposed changes externally for external review, but may not merge that pull/merge request into the "main branch" (that requires a human)


Like any computer system, an AI’s effectiveness depends on its input. This means that if you prepare the software (its code and documentation) to be easier for an AI to analyze, the results are likely to be much better.
> Therefore, improve the code and its documentation wherever they currently lack important, relevant information.
This means adding information where appropriate, such as type declarations, inline c

# Preparing CI/CD
> Before using an AI system to make changes to code, ensure you have a robust Continuous Integration / Continuous Delivery or Deployment (CI/CD) system that can rigorously check its work.


> Why should you set up AI logging early, and how should the logs be protected? You can’t log past events retroactively, and the AI shouldn’t be able to alter logs

> What should be done if you use AI to help create a threat model for your deployed system? Feed it code, docs, and past vulnerabilities, then review and refine what it produces