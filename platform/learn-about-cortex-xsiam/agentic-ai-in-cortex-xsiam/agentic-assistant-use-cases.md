# Agentic Assistant use cases
> Recommended prompts to automate your SOC using the Cortex Agentic Assistant in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: agentic-ai, licensing, onboarding
src: cortex-xsiam/learn-about-cortex-xsiam/agentic-ai-in-cortex-xsiam/agentic-assistant-use-cases, cortex-xdr/learn-about-cortex-xdr/agentic-ai-in-cortex-xdr/agentic-assistant-use-cases, cortex-cloud-posture-management/get-started/agentic-ai-in-cortex-cloud/agentic-assistant-use-cases, cortex-cloud-runtime-security/get-started/agentic-ai-in-cortex-cloud/agentic-assistant-use-cases, data-security-documentation/agentic-ai-and-cortex-agentic-assistant/agentic-assistant-use-cases

Discover how Cortex can streamline your security operations by exploring some key use cases.

### Chat prompt examples

Using chat prompt conversation starters in the Agentic Assistant simplifies and speeds up your interactions by providing pre-defined, common queries that guide you to relevant actions and information.

For example, a SOC analyst may see the following conversation starters under the chat prompt:

[only XSIAM]

* What are the top issues I should prioritize today?
* Show me all issues with an overdue SLA
* Which automations are waiting for my input?
* Clean up all expired indicators.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

* What are the top issues I should prioritize today?
* Show me all issues with an overdue SLA
* Which automations are waiting for my input?

[/only]

Additional examples of possible relevant prompts are:

* Read this [Unit42 blog](https://unit42.paloaltonetworks.com/threat-brief-ivanti-cve-2025-0282-cve-2025-0283/) and get all the CVEs. For every critical CVE found, check if my assets are vulnerable and isolate them.
* List recent security issues with high severity and an affected hostname that includes 'server'.
* Summarize the latest security issues from the past 24 hours
* How do I make a loop inside a playbook?
* What is the riskiest unresolved issue affecting our critical infrastructure?
* Show recent SSO-related issues
* Investigate this phishing issue and determine the source of the email and block any malicious indicators.
* Create a pie chart of the top 10 targeted assets over the last 7 days.
* Show critical assets by region in a bar chart.
* Create an line chart to show the trend of critical security issues over the past month.

[only XDR]

For more information on investigations, see [Use Cortex Agentic Assistant chat in an investigation](../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/use-cortex-agentic-assistant-chat-in-an-investigation.md).

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

For more information on investigations, see

[/only]

### Slack interaction with the Agentic Assistant example

[only XSIAM]

Slack chats with the Agentic Assistant bridge the gap between where your team collaborates and where security operations happen by enabling you to interact with agents directly within your daily communication workflow without needing to log in to Cortex XSIAM. For more information on interacting with an agent from Slack, see [Chat with an Agentic Assistant agent](../../detect-investigate-and-respond-to-threats/agentic-assistant-chat/chat-with-an-agentic-assistant-agent.md).

[/only]

[only XDR CLOUD-RT]

Slack chats with the Agentic Assistant bridge the gap between where your team collaborates and where security operations happen by enabling you to interact with agents directly within you daily communication workflow without needing to log in to Cortex. For more information on interacting with an agent from Slack, see [Chat with the Agentic Assistant from Slack](../../detect-investigate-and-respond-to-threats/agentic-assistant-chat/chat-with-the-agentic-assistant-from-slack.md).

[/only]

[only CLOUD-PM DSPM]

Slack chats with the Agentic Assistant bridge the gap between where your team collaborates and where security operations happen by enabling you to interact with agents directly within you daily communication workflow without needing to log in to Cortex. For more information on interacting with an agent from Slack, see [Chat with an Agentic Assistant agent](../../detect-investigate-and-respond-to-threats/agentic-assistant-chat/chat-with-an-agentic-assistant-agent.md).

[/only]

The following is an example scenario describing how you can monitor shift priorities, track SLAs, and review pending automations in Cortex directly from Slack.

[only XSIAM XDR]

### Initiation

[/only]

[only XSIAM]

Check the daily queue by opening your team's Slack channel and tagging **`@Your bot name`** with the prompt, "What are the top issues I should prioritize today and show me all issues with an overdue SLA?".

[/only]

[only XDR]

Check the daily queue by opening your team's Slack channel and tagging **`@Cortex Assistant`** with the prompt, "What are the top issues I should prioritize today and show me all issues with an overdue SLA?".

[/only]

[only XSIAM XDR]

### Agent selection

The bot responds with a dropdown menu of available public agents, and you select the appropriate agent to handle the request.

### Status update

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

1.  Initiation

    Check the daily queue by opening your team's Slack channel and tagging **`@Your bot name`** with the prompt, "What are the top issues I should prioritize today and show me all issues with an overdue SLA?".
2.  Agent selection

    The bot responds with a dropdown menu of available public agents, and you select the appropriate agent to handle the request.
3.  Status update

[/only]

The agent processes the request and replies in the thread, providing a summarized list of the highest-priority issues and any automations currently waiting for user input.

[only XSIAM XDR]

**Note:**
If a team member in the channel sees the summary and attempts to ask the agent, "Give me more details on the first SLA issue," the team member receives an access denied message because the active session is only available to you, the initiator.

### Handoff

[/only]

[only CLOUD-PM CLOUD-RT]

### Note
If a team member in the channel sees the summary and attempts to ask the agent, "Give me more details on the first SLA issue," the team member receives an access denied message because the active session is only available to you, the initiator.

4.  Handoff

[/only]

[only DSPM]

    If a team member in the channel sees the summary and attempts to ask the agent, "Give me more details on the first SLA issue," the team member receives an access denied message because the active session is only available to you, the initiator.
4.  Handoff

[/only]

[only XSIAM CLOUD-PM CLOUD-RT DSPM]

The session can remain open for up to two weeks, after which it automatically closes. To end a session, type **`@Your bot name`** so the rest of the team can engage.

Another team member can then tag **`@Your bot name`** to initiate a new session. Because the system pulls the last five messages in the thread, the agent understands the history of the conversation. The team member can simply prompt, "Assign the first overdue issue from that summary to me," and the agent will know which issue is being referenced.

[/only]

[only XDR]

The session can remain open for up to two weeks, after which it automatically closes. To end a session, type **`@Cortex Assistant reset`** so the rest of the team can engage.

Another team member can then tag **`@Cortex Assistant`** to initiate a new session. Because the system pulls the last five messages in the thread, the agent understands the history of the conversation. The team member can simply prompt, "Assign the first overdue issue from that summary to me," and the agent will know which issue is being referenced.

[/only]
