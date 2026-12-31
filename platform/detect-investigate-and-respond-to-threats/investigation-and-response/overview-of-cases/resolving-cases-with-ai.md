# Resolving cases with AI
> Use AI in Cortex to prioritize, investigate, and resolve security cases faster.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/resolving-cases-with-ai, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/overview-of-cases/resolving-cases-with-ai, cortex-cloud-posture-management/cases-and-issues/overview-of-cases/resolving-cases-with-ai, cortex-cloud-runtime-security/cases-and-issues/overview-of-cases/resolving-cases-with-ai, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/resolving-cases-with-ai

Cortex builds AI into every stage of the case lifecycle. Instead of handling issues one at a time, you work on the case as a whole, and AI agents can join your case team to work alongside you.

### Prioritization

* **Intelligent case grouping:** Cortex automatically groups related issues, assets, and artifacts into a single case that shows the full scope of an attack.
* **SmartScore prioritization:** Each case gets a SmartScore based on its severity and calculated risk, so you can handle the most critical threats, posture gaps, and health issues first.

### Investigation

* **AI-generated case summaries:** Get an instant analysis of the case's full scope and impact to speed up triage.
* **Agentic Assistant:** Chat with AI agents that understand the case context. Enter a prompt in natural language, and the agent plans and runs the most relevant actions, such as commands, playbooks, and scripts, to investigate complex threats like cloud identity theft or container breaches.

[only XSIAM XDR CLOUD-PM AGENTIX]

For more information, see [Get started with Agentic Assistant chat](../../agentic-assistant-chat/get-started-with-agentic-assistant-chat.md).

[/only]

[only CLOUD-RT]

For more information, see Get started with Agentic Assistant chat.

[/only]

### Remediation

* **Resolution Center:** Work through remediation tasks and recommendations that resolve the entire case. Track playbook and agent tasks across all issues, with in-context links to the Workplan, and see what is waiting for action, in progress, or completed.
* **Agents as case collaborators:** Dispatch one or more agents to a case from the Cases table. Each dispatched agent joins the case team and is listed with the other team members. When you dispatch an agent, you give it a prompt that defines its task. The agent can run the task once or repeatedly at a set interval. Agents triggered on the case's issues are added to the case team automatically.

Any case team member can follow an agent's progress in the Resolution Center and continue the conversation in the agent's session. When an agent needs a decision or approval, its task waits for you in the Resolution Center.
