# Best practices for using Agentic AI in Cortex Agentix

Path: Cortex AgentiX Documentation > Learn about Cortex AgentiX > Agentic AI in Cortex AgentiX > Best practices for using Agentic AI in Cortex Agentix
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/best-practices-for-using-agentic-ai-in-cortex-agentix
Part: 3 of 3
## Extend agents with MCP integrations

Connect third-party MCP servers so that agents can retrieve data and take actions in other tools, such as GitHub, Atlassian, or Cloudflare.

* **Separate read-only and read-write access.** Create one integration instance for read-only tools and a separate instance for tools that make changes.
* **Assign MCP tools only to the agents that need them.** MCP tool actions are available only to the custom agents you add them to.
* **Restrict MCP tools to specific roles.** Use integration permissions to limit which roles can use them.
* **Make sure tools are well described.** Cortex AgentiX creates actions only from MCP tools that have input and output descriptions.

For more information, see [Expand agent capabilities with MCP integrations](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agents-hub/expand-agent-capabilities-with-mcp-integrations).

## Bring agents into your team's daily work

*   **Work with agents in Slack.** After you set up the Slack v3 integration, tag your bot in a thread to work with a public agent. Keep the following in mind:

    * Each user's Slack email address must match their Cortex AgentiX user email.
    * Only the user who starts the session can send requests and approve sensitive actions.
    * To hand off the session, type `@<bot name> reset`.
    * The agent uses the last five messages in the thread for context.

    For more information, see [Chat with the Agentic Assistant from Slack](https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/agentic-assistant-chat/chat-with-the-agentic-assistant-from-slack).
* **Use agents at the start of every shift.** For example, ask "What are the top issues I should prioritize today?", "Show me all issues with an overdue SLA", or "Which automations are waiting for my input?"

## Measure and improve

* **Track usage.** Open the **Cortex Agentic Assistant** dashboard to see user prompts, automation rules that were triggered, and the agents your team uses most. For more information, see [Cortex Agentic Assistant dashboard](https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/cortex-agentic-assistant-dashboard).
* **Review the audit records.** See which agents and actions your team uses most and where users deny approvals.
* **Improve what isn't working.** If an agent often picks the wrong action, improve that action's goal, few-shot examples, and parameter descriptions. Refine agent instructions based on analyst feedback.
* **Remove what isn't used.** Disable agents and actions that nobody uses.
* **Manage cost.** Running XQL queries through an agent doesn't consume compute units. In AI prompt tasks, pass only the context keys that the prompt needs.
