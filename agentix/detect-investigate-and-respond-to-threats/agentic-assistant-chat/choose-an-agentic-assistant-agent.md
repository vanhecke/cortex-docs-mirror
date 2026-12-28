---
description: Choose a system or custom chat agent in Cortex AgentiX.
tags:
  - cortex-agentix
---

# Choose an Agentic Assistant agent

To use the Agentic Assistant, you first select the agent best suited for the task. Each agent is designed with specific goals and toolsets to address different aspects of security operations.

You can choose from system agents, public agents other users have created, or agents you have personally built and configured.

1. Within the chat prompt, click the agent icon on the left.
2. You can hover over each agent in the list to view a brief description of its primary focus.
3. Select the agent that best suits your current task or investigation.

![](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-e2793ee8bccac8dc28ff63a68114d486d23f7a41%2F3c302fe0f80a532d3273653ddde6ad435001a11c0fa19eaa60badee5bd3ed973.png?alt=media\&token=e81b483f-d48d-4cb8-a36b-baa1a1369829)

### Select an agent from Slack

Select an agent from Slack by sending a request and tagging your configured bot name in a thread (for example **`@Your bot name`**). Cortex Agentic Assistant returns a dropdown menu of available agents to select.

{% hint style="info" %}
Only public agents are supported via Slack.
{% endhint %}

### System agents

System agents are pre-built, mission-focused virtual personas provided out-of-the-box by Cortex AgentiX to handle specific security use cases without requiring manual configuration.

System agents come with defined roles and permissions; for example, the Threat Intel agent is pre-configured to enrich indicators, while the Help Center agent is designed specifically to retrieve documentation.

You can access additional system agents by enabling specific modules or licenses. Ensuring you have the relevant licenses active (for example, Cloud Posture or XSIAM Enterprise) will ensure the corresponding agents appear in your list. For instance, the Exposure Management agent helps prioritize risks but explicitly requires the Exposure Management add-on to function.

If a system agent is missing from your chat, it may be disabled or not included in your license. Go to the **Agentic Assistant Hub**, where you can view a list of all enabled and disabled agents (accessible via the side panel in the Agentic Assistant menu). An administrator may need to re-enable it to make it visible in your chat again.

Examples of specialized system agents:

| Agent Type          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IT                  | Automates identity lifecycle enforcement, real-time containment on hosts and networks, vulnerability and patch governance, asset intelligence upkeep, and end-to-end incident workflow coordination—delivering policy-driven remediation across the enterprise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Case Investigation  | Accelerate and simplify the analyst's workflow by converting complex data points, case context, and event relationships into clear, actionable insights. It understands the whole structure of a case, automatically highlights what matters most, and offers concise summaries that reduce noise and cognitive load. Beyond interpretation, it provides quick-access actions and guided steps that help analysts progress investigations with confidence and consistency. Its strength comes from its ability to reason across diverse evidence, stitch narrative context, and translate technical signals into meaningful next moves - enabling a smoother, more intuitive investigation experience end to end.                                        |
| Email Investigation | Automates the full lifecycle of email-borne threat response, spanning mailbox search, forensic collection, analysis, containment, and incident closure across all major mail platforms and security layers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Threat Intel        | Gathers fresh threat data, enriches indicators and vulnerabilities, links them to past or current incidents, and publishes clear briefings so the whole SOC acts on the latest attacker tactics.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Help Center         | <p>An AI-powered assistant that helps you troubleshoot issues across the entire Cortex product suite through natural language conversation. Using official documentation, the agent diagnoses your tenant's security, health, and workflows to deliver data-backed guidance and automatically prefill support tickets.<br>Access the Help Center Agent from <strong>Help</strong> → <strong>Get Support</strong>, or by clicking the <strong>Agentic Assistant</strong> icon in the top-right corner of the tenant and choosing the Help Center agent from the list.<br>For more information, see <a href="streamline-troubleshooting-and-support-with-the-help-center-agent">Streamline troubleshooting and support with the Help Center agent</a>.</p> |
| Network Security    | Audits next-gen firewalls for vulnerabilities, expired certificates, outdated software, risky or unused rules, capacity limits, and other misconfigurations. It searches logs for threats and then automates or guides clean-ups and upgrades to keep the network secure.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

#### Recommended agents

In some cases, the system may suggest you switch agents based on the page you are viewing. For example, if you are viewing a case and have a chat with the Threat Intel agent open, the system will suggest switching to the Case Investigation agent for more relevant results.
