# Best practices for using Agentic AI in Cortex Agentix

Path: Cortex AgentiX Documentation > Learn about Cortex AgentiX > Agentic AI in Cortex AgentiX > Best practices for using Agentic AI in Cortex Agentix
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/best-practices-for-using-agentic-ai-in-cortex-agentix
Part: 2 of 3
## Prepare your environment

Agents can only use content that's installed, configured, and allowed by your permissions. Set up the foundation before you invite users.

* **Enable the Agents & LLM Experience.** Go to **Settings** → **Configurations** → **General** → **Server Settings** → **AI Configuration**.
* **Connect the integrations your agents need.** Actions that use an integration command work only when that integration is installed and active. In the **Agentic Assistant Hub**, open each system agent that you plan to use and look for actions with the **Unavailable content** status. Install and configure only the content packs that are relevant to your organization. For more information, see [Manage agents](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agents-hub/manage-agents).
* **Confirm that user roles and scopes are correct.** Agents run with the permissions of the user who invokes them. A system or public agent might include actions that a user doesn't have permission to run. In that case, the agent can't run those actions for that user.

## Roll out access in stages

Configure role-based access control (RBAC) before you give users access to agents. In the role settings, the **Cortex Agentic Assistant** permissions let you separate who uses agents from who builds and manages them.

| Permission | Recommended for |
| --- | --- |
| **Interact with agents** | Analysts who chat with agents. |
| **Manage actions** | Automation engineers who turn scripts, commands, and AI prompts into actions. |
| **Manage agents** | Users who build their own custom agents. |
| **Agents admin** | A small group that owns agent quality, enables or disables system agents and actions, and manages knowledge. |

We recommend that you start with a pilot group that has **Interact with agents** and uses the system agents. Expand access as your team gains confidence. For more information, see [Agentic Assistant role-based access control](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agentic-assistant-role-based-access-control).

## Start with system agents

System agents are ready to use and are designed for common security operations tasks.

* **Choose the agent that fits the task.** For example:
  * Use the **Help Center** agent to answer product questions and open a support case.
  * Use the **Automation Engineer** agent to create and update scripts.
  * Use the **Email Investigation** agent to search mailboxes, collect evidence, and contain email-borne threats.
  * Use the **Threat Intel** agent to enrich indicators and link threat data to your cases.
  * Use the **Case Investigation** agent in a case to get summaries and investigation guidance. For more information, see [Agentic Assistant - Case Investigation agent](https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/start-case-analysis/agentic-assistant-case-investigation-agent).
* **Tailor system agents to your team.** Add specific instructions to a system agent to set its tone, output format, and priorities.
* **Disable agents you don't use.** A shorter agent list helps analysts choose the right agent quickly.

For the full list of system agents, see [Manage Cortex AgentiX agents](https://cortex-docs.paloaltonetworks.com/cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/manage-cortex-agentix-agents) and [Choose an Agentic Assistant agent](https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/agentic-assistant-chat/choose-an-agentic-assistant-agent).

## Build focused custom agents

Build custom agents when your team has a repeatable workflow that the system agents don't cover.

* **Build one agent for each workflow.** An agent can only use the actions assigned to it and can't call other agents. Assign every action that the workflow needs, and nothing more.
* **Separate investigation from response.** For example, create a read-only agent that gathers information, and a separate agent that can take response actions.
* **Write clear specific instructions.** Describe three things:
  * **Role:** Who the agent is. For example, "You are a SOC tier 1 analyst responsible for triaging alerts and deciding whether each alert is a true or false positive."
  * **Instructions:** How the agent works. For example, "Follow the NIST framework and give clear, concise recommendations."
  * **Structure:** How the agent formats its response. For example, Markdown tables or JSON.
* **Add conversation starters.** Add up to four example prompts that show users what the agent can do.
* **Add the XQL action when the agent needs to query data.** A custom agent can run XQL queries only if you assign the **Cortex - Run XQL Query** action. System agents include this action by default.
* **Share agents deliberately.** Custom agents are private by default. Make an agent public when your team should use it. Only public agents are available in Slack.

For more information, see [Build agents](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agents-hub/build-agents).

## Turn your automation into effective actions

Your existing playbooks, scripts, and integrations are what make agents useful. When you register them as actions, help the agent understand when and how to use each one.

* **Describe the action clearly.** Give each action a short, specific **Name** and a clear **Goal**. Add **Few-shot examples** that show when the agent should use the action.
* **Expose only the parameters that the agent needs.** Select only the inputs and outputs that matter, add descriptions where they're missing, and set default values. Focused actions lead to more accurate plans.
* **Reuse actions where possible.** When you register content that's already registered, Cortex AgentiX shows the existing actions. Check whether one of them meets your needs before you create a new one.
* **Restrict powerful commands to specific roles.** Use [integration permissions](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/integrations/configure-integration-permissions) to control which roles can run actions that are based on integration commands.

For more information, see [Register actions](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agents-hub/register-actions) and [Manage actions](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agents-hub/manage-actions).

## Keep people in control of changes

Cortex AgentiX is designed so that agents never have more access than the user who runs them. Use these controls to keep your team in charge of changes to your environment.

* **Require approval for actions that change your environment.** New actions are marked as sensitive by default, which means a user must approve them before they run. Keep this setting for any action that changes systems or affects cost, such as revoking user access. You can change this setting for each action in the **Agentic Assistant Hub**.
* **Avoid unnecessary approvals for read-only actions.** Clear the sensitive setting only for actions that don't change anything, such as enrichment lookups. This keeps analysts focused on the approvals that matter.
* **Review MCP tools before you remove approval.** Actions created from MCP server tools are also marked as sensitive by default.
* **Verify AI output before you act on it.** Treat agent findings, summaries, and generated queries as a starting point. Train analysts to review AI-generated content critically, especially before they approve an action.
* **Review the plan.** In the chat, expand **Plan** to see how the agent understood your request, which steps it planned, and which actions it used.
* **Audit agent activity.** Every action an agent runs is saved in an audit dataset, including which agent ran it and which user invoked it. Review this activity regularly.

For more information, see [Agentic Assistant security](https://cortex-docs.paloaltonetworks.com/cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/agentic-assistant-security).

## Write effective requests

The quality of an agent's plan depends on the quality of your request.

* **State the goal, scope, and output.** For example, "List high-severity issues from the last 24 hours where the hostname includes 'server', and show them in a table."
* **Combine steps in one request.** Agents can plan multi-step work. For example, "Investigate this phishing issue, find the source of the email, and block any malicious indicators."
* **Start from the right place.** Open the Agentic Assistant from a case so the agent starts with the relevant context.
* **Choose the right model.** If your region supports the model selector, choose a model for each chat based on the task. For available models, see [Agentic AI in Cortex AgentiX](https://cortex-docs.paloaltonetworks.com/cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix).

For example prompts, see [Cortex AgentiX use cases](https://cortex-docs.paloaltonetworks.com/cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/cortex-agentix-use-cases).

## Query your data with natural language

Analysts can ask an agent to create and run XQL queries in plain language, so they can explore datasets without knowing XQL syntax.

* **Ask for a query explicitly.** Use phrases such as "Create an XQL query to…", "Build an XQL query for…", or "Generate an XQL query that…". Include the dataset, time range, filters, and the fields you want to see.
* **Make sure the agent can run queries.** Every agent can translate a request into XQL with the built-in TextToXQL action. This action is hidden and doesn't appear in the **Agentic Assistant Hub**. To run the query, the agent also needs the **Cortex - Run XQL Query** action. System agents include it by default, but you must add it to custom agents.
* **Use generated queries for system datasets.** The agent can't generate queries for custom datasets. For a custom dataset, write the query yourself and ask the agent to run it.
* **Expect permissions to apply.** The agent might generate a query for a dataset that you don't have permission to access, but the query runs only if you have permission to access that dataset.
* **Review the query before you rely on the results.** You can let the agent run the query automatically or run it yourself. Check the generated query, especially for investigation and reporting work.
* **Pivot to the XQL page for full results.** The chat shows a preview of the results. Open the XQL page to see the full dataset and refine the query.
* **Query without worrying about compute units.** Running XQL queries through an agent doesn't consume compute units, even when the query is part of a multi-step plan.

For more information, see [Create and run XQL queries with Agentic Assistant chat](https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/agentic-assistant-chat/create-and-run-xql-queries-with-agentic-assistant-chat).

## Choose the right type of automation

Use each capability for the work it does best. Many teams combine several of them.

| Use | When | Example |
| --- | --- | --- |
| **Playbook** | The workflow is known and should run the same way every time. | Triage every new phishing issue. |
| **AI prompt task in a playbook** | A playbook step needs reasoning over data that the playbook already has. | Extract indicators from an email body, then branch on the result. |
| **Agentic Response (preview)** | An automation rule should hand a short, less predictable workflow to an agent. | When a phishing issue is created, hunt for related recipients and hosts that connected to the attacker's infrastructure. |
| **Agent** | The task is ad hoc, exploratory, or doesn't follow a fixed workflow. | "Read this threat report, find the CVEs, and check whether any of my assets are affected." |

When you add AI prompt tasks to playbooks:

* **Pass only the data that the prompt needs.** Map inputs to specific context keys, such as `${issue.creation_date}`, instead of the whole issue. This improves accuracy and reduces cost.
* **Use the Optimize button** in the prompt editor to improve your prompt's wording.
* **Follow the prompt with a logic step.** AI prompt tasks can't take actions or make branching decisions, and they always return text. Add a parsing script or conditional task after the prompt.
* **Configure retries.** Set **On Error** retries for the task.

For more information, see [Write effective prompts](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/ai-prompts/write-effective-prompts) and [Add AI Prompt tasks](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/add-objects-from-the-task-library/add-ai-prompt-tasks).

## Automate response with Agentic Response (preview)

Agentic Response lets an automation rule trigger an agent when matching issues are created. The agent reasons through the task on its own, without interactive chat, and analysts step in only when an approval is needed.

> **Note:** Agentic Response is a preview feature and isn't enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).

* **Use Agentic Response for short, less predictable workflows.** Keep long, highly deterministic workflows in playbooks. Good use cases include phishing forensics and blast-radius hunting, data exfiltration containment, and choosing which pre-approved playbook to run based on the root cause of a cloud misconfiguration.
* **Choose a focused agent.** Select an agent that has only the actions that the workflow needs. Follow the same guidance as for [custom agents](#build-focused-custom-agents).
* **Write a self-contained prompt.** The agent can't ask follow-up questions, so the prompt and the issue must provide everything it needs. By default, the agent sees the issue ID, name, description, severity, and category name. To give it more context, map other issue fields to prompt inputs.
* **Test the prompt before you enable the rule.** Confirm that the agent's reasoning and plan match the outcome you expect.
* **Keep sensitive actions sensitive.** The agent doesn't run sensitive actions automatically. Instead, it pauses and creates a pending task in the case **Resolution Center** for an analyst to approve or deny.
* **Monitor agent runs.** The **Issues** table shows the agent running on each issue and its status (Running, Pending, Done, or Error). Review the agent's reasoning, plan, and conversation in the issue's **Resolution** tab or in the case **Resolution Center**. Agent runs are also logged in the **War Room** and in audit logs.

For more information, see [Agentic Response (preview)](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/agentic-response-preview) and [Create an automation rule](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/create-an-automation-rule).

## Use AI to build and improve automation

* **Create scripts faster.** Ask the Automation Engineer agent to draft, refine, and deploy Python scripts from a natural language description. For more information, see [Accelerate script development using the Automation Engineer agent](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/scripts/accelerate-script-development-using-the-automation-engineer-agent).
* **Create and improve playbooks (preview).** Open a playbook in edit mode and describe what you want the Agentic Playbook Builder to create or change, such as "Add a step to block the domain in Okta". You can also ask it to explain how part of the playbook works, such as a specific conditional branch. Refine the result with follow-up requests instead of trying to write a perfect first prompt. If the builder can't find the content it needs, it adds a placeholder task for you to complete. Playbooks that the builder creates or changes are tagged **AI Assisted**, and you can compare or revert revisions. The Agentic Playbook Builder isn't enabled by default. To request access, contact Cortex Product Management. For more information, see [Agentic Playbook Builder for playbook development (preview)](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/playbooks#agentic-playbook-builder-for-playbook-development-preview).\
  Note: The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).
* **Test AI-generated content before production.** Review and test generated scripts and playbooks the same way you test any other change. For more guidance, see [Best practices for playbooks](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/playbooks/best-practices-for-playbooks).
* **Use a development tenant if you have one.** Build and test new custom agents and actions in a development tenant before you make them available in production.

## Give agents your organization's knowledge

> **Note:** The Knowledge Center is a preview feature and isn't enabled by default. To request access, contact Cortex Product Management.

* **Ground agents in your procedures.** In the **Knowledge Center**, upload SOPs, policies, frameworks, and analyst notes, or link pages from sources such as Confluence or Google Drive.
* **Keep knowledge current.** Turn on **Auto sync** for linked sources so that they sync every 24 hours and agents use the latest version.
* **Share knowledge only with the agents that need it.** Assign each source to specific agents instead of all agents.
* **Check the sources.** Agent responses show references indicating which knowledge was used, and the audit log includes the name of the knowledge source.

For more information, see [Bring your own knowledge](../../configure-cortex-agentix/configure-the-cortex-agentic-assistant/agents-hub/bring-your-own-knowledge.md).

