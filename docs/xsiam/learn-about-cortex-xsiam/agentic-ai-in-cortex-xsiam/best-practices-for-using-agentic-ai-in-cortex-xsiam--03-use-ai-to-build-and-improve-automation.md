# Best practices for using Agentic AI in Cortex XSIAM

Path: Cortex XSIAM Documentation > Learn about Cortex XSIAM > Agentic AI in Cortex XSIAM > Best practices for using Agentic AI in Cortex XSIAM
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/learn-about-cortex-xsiam/agentic-ai-in-cortex-xsiam/best-practices-for-using-agentic-ai-in-cortex-xsiam
Part: 3 of 3
## Use AI to build and improve automation

* **Create scripts faster.** Ask the Automation Engineer agent to draft, refine, and deploy Python scripts from a natural language description. For more information, see [Accelerate script development using the Automation Engineer agent](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/automations/scripts/accelerate-script-development-using-the-automation-engineer-agent).
* **Create and improve playbooks (preview).** Open a playbook in edit mode and describe what you want the Agentic Playbook Builder to create or change. Refine the result with follow-up requests instead of trying to write a perfect first prompt. If the builder can't find the content it needs, it adds a placeholder task for you to complete. Playbooks that the builder creates or changes are tagged **AI Assisted**, and you can compare or revert revisions. For more information, see [Agentic Playbook Builder (Preview)](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/automations/playbooks#agentic-playbook-builder-for-playbook-development-preview).\
  Note: The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).
* **Test AI-generated content before production.** Review and test generated scripts and playbooks the same way you test any other change. For more guidance, see [Best practices for playbooks](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/automations/playbooks/best-practices-for-playbooks).
* **Use a development tenant if you have one.** Build and test new custom agents and actions in a development tenant before you make them available in production.

## Give agents your organization's knowledge

* **Ground agents in your procedures.** In the **Knowledge Center**, upload SOPs, policies, frameworks, and analyst notes, or link pages from Confluence or Google Drive. Supported file types are MD, JSON, JSONL, CSV, DOC, and DOCX, up to 5 MB per file. The Knowledge Center is in preview and isn't enabled by default.
* **Keep knowledge current.** Turn on **Auto sync** for linked sources so that agents use the latest version.
* **Share knowledge only with the agents that need it.** Monitor your tenant's source limit in the Knowledge Center.
* **Check the sources.** Agent responses include references that show which knowledge was used.

For more information, see [Bring your own knowledge](../../configure-cortex-xsiam/configure-the-cortex-agentic-assistant-1/agents-hub/manage-knowledge-sources-preview.md).

## Extend agents with MCP integrations

Connect third-party MCP servers so that agents can retrieve data and take actions in other tools, such as GitHub, Atlassian, or Cloudflare.

* **Separate read-only and read-write access.** Create one integration instance for read-only tools and a separate instance for tools that make changes.
* **Assign MCP tools only to the agents that need them.** MCP tool actions are available only to the custom agents you add them to.
* **Restrict MCP tools to specific roles.** Use integration permissions to limit which roles can use them.
* **Make sure tools are well described.** Cortex XSIAM creates actions only from MCP tools that have input and output descriptions.

For more information, see [Expand agent capabilities with MCP integrations](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/configure-the-cortex-agentic-assistant-1/agents-hub/expand-agent-capabilities-with-mcp-integrations).

## Bring agents into your team's daily work

*   **Work with agents in Slack.** After you set up the Slack v3 integration, tag your bot in a thread to work with a public agent. Keep the following in mind:

    * Each user's Slack email address must match their Cortex XSIAM user email.
    * Only the user who starts the session can send requests and approve sensitive actions.
    * To hand off the session, type `@<bot name> reset`.
    * The agent uses the last five messages in the thread for context.

    For more information, see [Chat with the Agentic Assistant from Slack](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/agentic-assistant-chat/chat-with-the-agentic-assistant-from-slack).
* **Use agents at the start of every shift.** For example, ask "What are the top issues I should prioritize today?", "Show me all issues with an overdue SLA", or "Which automations are waiting for my input?"

## Measure and improve

* **Track usage.** In the **XSIAM Command Center**, open the **Cortex Agentic Assistant** view to see agent plans, user prompts, and open cases. Review agent activity in the audit records to see which agents and actions your team uses most and where users deny approvals.
* **Improve what isn't working.** If an agent often picks the wrong action, improve that action's goal, few-shot examples, and parameter descriptions. Refine agent instructions based on analyst feedback.
* **Remove what isn't used.** Disable agents and actions that nobody uses.
* **Manage cost.** Running XQL queries through an agent doesn't consume compute units. In AI prompt tasks, pass only the context keys that the prompt needs.
