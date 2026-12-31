# Agentic Assistant components and concepts
> Understand Cortex Agentic Assistant components, including agents, actions, and their relationships.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/configure-the-cortex-agentic-assistant-1/agentic-assistant-components-and-concepts, cortex-xdr/configure-cortex-xdr/configure-and-deploy-cortex-xdr/configure-the-cortex-agentic-assistant/agentic-assistant-components-and-concepts, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agentic-assistant-components-and-concepts, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agentic-assistant-components-and-concepts, cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agentic-assistant-components-and-concepts

The Cortex Agentic Assistant uses the following components and concepts:

| Name | Description |
|---|---|
| Actions | Actions wrap diverse capabilities (such as playbooks, scripts, and commands) to make them accessible and executable by an agent. You can use out-of-the-box system actions or register new actions. |
| Agent | An agent is a virtual persona that creates and executes domain-specific plans, at your request, to assist in your day-to-day SOC operations. An agent has roles and permissions that provide guardrails. Each agent is assigned a collection of actions that it can use as part of plans.
The agent chooses the most relevant actions to fulfill a user's request. Agents process user requests, create plans, and orchestrate actions based on their goals and permissions (RBAC and SBAC).
You can use the following types of agents:

[only XSIAM XDR CLOUD-PM CLOUD-RT]

- System agents that are provided for specific use cases.

[/only]

[only AGENTIX]

- System agents that are provided by Cortex AgentiX for specific use cases.

[/only]

- Custom agents that users have created.

[only XSIAM]

Some agents provide relevant chat conversation starters under the chat prompt. For examples of conversation starters, see [Agentic Assistant use cases](../../learn-about-cortex-xsiam/agentic-ai-in-cortex-xsiam/agentic-assistant-use-cases.md).
**Note**
Agents are bound by the same rules and robust permissions as a human user. In addition, you can mark actions that make real-world changes in production systems as sensitive, requiring a quick manual review and confirmation, ensuring peace of mind before critical system changes are made.
|
| Plan | A sequence of actions that run in parallel or sequentially to satisfy a user request. The agent dynamically chooses relevant actions to resolve the prompt. |
| Conversation | A sequence of user requests that maintains context across interactions. |
| Shared conversation | A conversation that Cortex XSIAM creates when an automation rule triggers an agent on an issue. Multiple analysts can view and contribute to a shared conversation. |
| Knowledge | In the **Knowledge Center**, you can ground AI agents in your organization's business-specific source of truth by managing internal knowledge sources. You can also leverage built-in Cortex (system) knowledge to provide agents with deep product expertise and technical platform logic. This enables agents to act as context-aware extensions of your team that understand both your internal workflows and the underlying platform. |
| Request | A user request from the agent with an end goal, triggering a plan. |
| Screen awareness | Information about the page you are viewing (such as visible table rows, active filters, and page details on Cases, Issues, or Assets views) that the assistant reads so you do not need to retype screen details in your chat. |

[/only]

[only XDR]

Some agents provide relevant chat conversation starters under the chat prompt. For examples of conversation starters, see [Agentic Assistant chat](../../detect-investigate-and-respond-to-threats/agentic-assistant-chat.md).
**Note**
Agents are bound by the same rules and robust permissions as a human user. In addition, you can mark actions that make real-world changes in production systems as sensitive, requiring a quick manual review and confirmation, ensuring peace of mind before critical system changes are made.
|
| Plan | A sequence of actions that run in parallel or sequentially to satisfy a user request. The agent dynamically chooses relevant actions to resolve the prompt. |
| Conversation | A sequence of user requests that maintains context across interactions. |
| Knowledge | In the **Knowledge Center**, you can ground AI agents in your organization's business-specific source of truth by managing internal knowledge sources. You can also leverage built-in Cortex (system) knowledge to provide agents with deep product expertise and technical platform logic. This enables agents to act as context-aware extensions of your team that understand both your internal workflows and the underlying platform. |
| Request | A user request from the agent with an end goal, triggering a plan. |
| Screen awareness | Information about the page you are viewing, such as visible table rows, active filters, and page details on Cases, Issues, or Assets views, that the assistant reads so you do not need to retype screen details in your chat. |

[/only]

[only CLOUD-PM]

Some agents provide relevant chat conversation starters under the chat prompt. For examples of conversation starters, see [Agentic Assistant use cases](../../learn-about-cortex-xsiam/agentic-ai-in-cortex-xsiam/agentic-assistant-use-cases.md).
**Note**
Agents are bound by the same rules and robust permissions as a human user. In addition, you can mark actions that make real-world changes in production systems as sensitive, requiring a quick manual review and confirmation, ensuring peace of mind before critical system changes are made.
|
| Plan | A sequence of actions that run in parallel or sequentially to satisfy a user request. The agent dynamically chooses relevant actions to resolve the prompt. |
| Conversation | A sequence of user requests that maintains context across interactions. |
| Knowledge | In the **Knowledge Center**, you can ground AI agents in your organization's business-specific source of truth by managing internal knowledge sources. You can also leverage built-in Cortex (system) knowledge to provide agents with deep product expertise and technical platform logic. This enables agents to act as context-aware extensions of your team that understand both your internal workflows and the underlying platform. |
| Request | A user request from the agent with an end goal, triggering a plan. |
| Screen awareness | Information about the page you are viewing, such as visible table rows, active filters, and page details on Cases, Issues, or Assets views, that the assistant reads so you do not need to retype screen details in your chat. |

[/only]

[only CLOUD-RT]

Some agents provide relevant chat conversation starters under the chat prompt. For examples of conversation starters, see Agentic Assistant use cases.
**Note**
Agents are bound by the same rules and robust permissions as a human user. In addition, you can mark actions that make real-world changes in production systems as sensitive, requiring a quick manual review and confirmation, ensuring peace of mind before critical system changes are made.
|
| Plan | A sequence of actions that run in parallel or sequentially to satisfy a user request. The agent dynamically chooses relevant actions to resolve the prompt. |
| Conversation | A sequence of user requests that maintains context across interactions. |
| Knowledge | In the **Knowledge Center**, you can ground AI agents in your organization's business-specific source of truth by managing internal knowledge sources. You can also leverage built-in Cortex (system) knowledge to provide agents with deep product expertise and technical platform logic. This enables agents to act as context-aware extensions of your team that understand both your internal workflows and the underlying platform. |
| Request | A user request from the agent with an end goal, triggering a plan. |
| Screen awareness | Information about the page you are viewing, such as visible table rows, active filters, and page details on Cases, Issues, or Assets views, that the assistant reads so you do not need to retype screen details in your chat.

[/only]

[only AGENTIX]

Some agents provide relevant chat conversation starters under the chat prompt. For examples of conversation starters, see [Cortex AgentiX use cases](../../learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/cortex-agentix-use-cases.md).
**Note**
Agents are bound by the same rules and robust permissions as a human user. In addition, you can mark actions that make real-world changes in production systems as sensitive, requiring a quick manual review and confirmation, ensuring peace of mind before critical system changes are made.
|
| Plan | A sequence of actions that run in parallel or sequentially to satisfy a user request. The agent dynamically chooses relevant actions to resolve the prompt. |
| Conversation | A sequence of user requests that maintains context across interactions. |
| Knowledge | In the **Knowledge Center**, you can ground AI agents in your organization's business-specific source of truth by managing internal knowledge sources. You can also leverage built-in Cortex (system) knowledge to provide agents with deep product expertise and technical platform logic. This enables agents to act as context-aware extensions of your team that understand both your internal workflows and the underlying platform. |
| Request | A user request from the agent with an end goal, triggering a plan. |
| Screen awareness | Information about the page you are viewing, such as visible table rows, active filters, and page details on Cases and views, that the assistant reads so you do not need to retype screen details in your chat.

[/only]

[only CLOUD-RT AGENTIX]

|

[/only]
