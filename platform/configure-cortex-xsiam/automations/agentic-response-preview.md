# Agentic Response (Preview)
> Use Agentic Response in Cortex to trigger AI agents from automation rules and collaborate with the agent in a shared conversation on the issue.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/agentic-response-preview, cortex-agentix/configure-cortex-agentix/automations/agentic-response-preview

Agentic Response (preview) allows you to trigger AI agents directly from automation rules to handle non-linear security scenarios. While complex, highly deterministic workflows are still best suited for standard playbooks, Agentic Response provides a solution for less lengthy and less predictable workflows. By integrating AI intelligence directly into SOC workflows, agents can adapt to unpredictable scenarios without requiring you to program every condition. Agentic Response is effective for targeted, end-to-end flows where agents can reason through tasks, reducing the need to build and maintain highly extensive workflow configurations.

[only XSIAM]

**Note:**
The Agentic Response preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).

### Agentic Response use cases

[/only]

[only AGENTIX]

Potential use cases include:

[/only]

* **Phishing forensics (deep hunt & blast radius):** Converting threat intel into XQL queries to autonomously map recipient and host connections to attacker infrastructure.
* **Data exfiltration (containment & L1 remediation)**: Automatically pulling in relevant data points.
* **Cloud misconfiguration (dynamic playbook routing)**: Analyzing root causes, such as unauthorized access, and dynamically choosing which specialized, pre-approved security playbook to trigger based on the findings.

### Configure Agentic Response agents and prompts

The foundation of Agentic Response is defining exactly what the agent should do when the automation rule is triggered. You initiate this workflow by selecting an appropriate agent and providing it with a dedicated prompt tailored to your specific use case.

The agent runs autonomously and requires user input only to approve sensitive actions. All of the inputs the agent needs at the start of the run must be provided in the prompt inputs or gathered from the issue.

When an automation rule triggers the agent, Cortex creates a shared conversation for the issue. Multiple users can open the shared conversation to review the agent's work. Users can also ask follow-up questions and give the agent more instructions.

When triggered, the agent automatically ingests relevant data points from the issue, eliminating the need to manually map context fields for every run. By default, the agent can view basic details such as the issue ID, name, description, severity, and category name. If you need the agent to evaluate additional data points, you can configure them as inputs to the prompt. This allows you to create dynamic, context-aware prompts by linking placeholders directly to your existing issue fields.

[only XSIAM]

### Test Agentic Response prompt

[/only]

[only AGENTIX]

### Test Agentic Response prompts

[/only]

Since agent execution is completely autonomous, thoroughly testing the prompt is a critical step before deploying the automation rule. Testing allows you to verify that the agent's reasoning and execution plan align with your desired outcome.

### Monitor Agentic Response activity and approvals

After an agent is triggered, you can view its step-by-step reasoning, execution plan, and the full conversation directly from the **Resolution** tab on an issue, or from the side panel in the case **Resolution Center**. To ensure you maintain human-in-the-loop control over your environment, agents do not automatically execute any actions marked as sensitive. If an agent requires a sensitive action, it pauses execution and generates a pending task in the case **Resolution Center**. The approval request also appears in the shared conversation. Before the agent continues, a user must approve or decline the action from either location.

The **Issues** table includes the name of the agent running on an issue, as well as the status (Running, Pending, Completed, or Error). The **Resolution Center** for a case displays agent pending tasks, errors, and completed runs. Agent runs are logged in the **War Room** and also appear in audit logs.

### Shared conversations for Agentic Response

When an automation rule triggers an agent on an issue, Cortex creates a shared conversation for that issue. The shared conversation is a single chat between the agent and every user who works on the issue.

Use the shared conversation to:

* Review the agent's work: View the agent's actions and outputs.
* Continue the investigation: Ask the agent follow-up questions or give it more instructions.
* Run collaborative investigations: See messages from other users on the issue. Each message is attributed to the user who sent it.

The shared conversation behaves as follows:

* The shared conversation is available from the agent card on the **Resolution** tab of the issue and from the agent task in the case **Resolution Center**. It doesn't appear in your personal chat history.
* To send messages or respond to approval requests in the shared conversation, you need the **Interact with agents** permission. Without this permission, you can read the conversation but you can't send messages or respond to approval requests.
* The agent processes one message at a time. While the agent responds, other users can type a message but can't send it until the agent finishes.
* If the agent is disabled, the shared conversation becomes read-only.
* Shared conversations are created only by automation rules that trigger an agent.

Automation rules can trigger AI agents when issues are created that meet your specific criteria. To implement Agentic Response capabilities, [Create an automation rule](create-an-automation-rule.md).
