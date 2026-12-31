# Chat with an Agentic Assistant agent
> Tips for chatting with the Cortex Agentic Assistant in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/agentic-assistant-chat/chat-with-an-agentic-assistant-agent, cortex-xdr/detect-investigate-and-respond-to-threats/agentic-assistant-chat/chat-with-an-agentic-assistant-agent, cortex-cloud-posture-management/agentic-assistant/chat-with-an-agentic-assistant-agent, cortex-cloud-runtime-security/agentic-assistant-chat/agentic-assistant-chat/chat-with-an-agentic-assistant-agent, cortex-agentix/detect-investigate-and-respond-to-threats/agentic-assistant-chat/chat-with-an-agentic-assistant-agent

After choosing an agent, type a request using natural language. Be as clear and specific as possible. Submit your request by pressing **Enter** or clicking the submit arrow. Some agents provide relevant chat conversation starters under the chat prompt.

During a conversation, when an agent is formulating a plan or executing steps, clicking the agent will show which actions it is using. You can scroll between the actions or close the panel.

[only XSIAM AGENTIX]

**Note:**
If Agentic Response started a shared conversation for an issue, open it from the agent card on the **Resolution** tab of the issue or by clicking **Open Conversation** on the agent task in the case **Resolution Center**. The shared conversation doesn't appear in your chat history. The agent selected in the automation rule answers your prompts. To send prompts, you need the **Interact with agents** permission. Each message shows the initials of the analyst who sent it. Hover over the initials to see the full name. If the agent is disabled, the conversation is read-only.

[/only]

**Prompt examples**

Using chat prompt conversation starters in the Agentic Assistant simplifies and speeds up your interactions by providing pre-defined, common queries that guide you to relevant actions and information.

For example, a SOC analyst may see the following conversation starters under the chat prompt:

[only XSIAM]

* What are the top issues I should prioritize today?
* Show me all issues with an overdue SLA
* Which automations are waiting for my input?
* Clean up all expired indicators.
* Create a visual representation of the top 10 targeted assets over the last 7 days.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

* What are the top issues I should prioritize today?
* Show me all issues with an overdue SLA
* Which automations are waiting for my input?
* Create a visual representation of the top 10 targeted assets over the last 7 days.

[/only]

**Best practices for prompting**

*   Be clear and specific

    Clearly state your objective and provide the necessary context. Instead of "Fix the issue," try "Investigate issue 1234 and isolate any affected hosts on which malware has been identified." Specify exact values, IDs, and relevant details.
*   Break down complex tasks

    For multi-step processes, break your request into smaller steps within a prompt. This allows the agent to focus, validate each step, and helps guide the flow.
*   Include key information

    If not available from the current case context, always include relevant incident IDs, indicator values (such as IP addresses and file hashes), or entity names directly in your prompt. The more precise the initial information, the better the agent can leverage its actions and context.
*   Specify a desired output or action:

    If you need a particular type of output (for example, "Summarize the findings," "List all affected assets") or a specific action (for example, "Isolate host X," "Block IP Y on firewall"), explicitly state it.

**Considerations for Slack interactions with Agentic Assistant agents**

When interacting with the Cortex Agentic Assistant directly within Slack, keep the following in mind to maintain session integrity and secure access:

*   Chat context

    When an agent is tagged, the system automatically pulls in the last five messages in the thread (or up to the last bot interaction) so the agent understands the conversation's history.
*   Single player model

    The first user to tag the bot becomes the initiator, and only this user can issue commands. If another user tries to send a prompt, they receive an **Access Denied** message.
*   The reset command

    To hand off a session to another user or start fresh, any user in the Slack thread can type **`@Cortex Assistant reset`**. This ends the session and allows a new initiator to take over.
*   Approving sensitive actions (hard locks)

[only XSIAM XDR CLOUD-PM CLOUD-RT]

    Sensitive actions require approval. In Slack, this triggers a hard lock where the agent refuses text input and displays **Approve** (green) and **Deny** (red) buttons, and only the initiator can click these buttons. If the initiator does not respond within two weeks, the request is automatically denied and the chat will close.
*   Providing feedback

    After a final result or remediation is executed, you can provide feedback directly in Slack using thumbs up or thumbs down.
* Additional considerations
  * Small tables (less than 5 rows) are rendered as Markdown, while larger tables will be summarized with a link to view the full results. Code and logs will use standard Slack code blocks.
  * Chat artifacts are not visible via Slack.

[/only]

[only AGENTIX]

    Sensitive actions require approval. In Slack, this triggers a hard lock where the agent refuses text input and displays **Approve** (green) and **Deny** (red) buttons, and only the initiator can click these buttons. If the initiator does not respond within two weeks, the request is automatically denied, and the chat will close.
*   Providing feedback

    After a final result or remediation is executed, you can provide feedback directly in Slack using thumbs up or thumbs down.
* Additional considerations
  * Small tables (fewer than 5 rows) are rendered as Markdown, while larger tables will be summarized with a link to view the full results. Code and logs will use standard Slack code blocks.
  * Chat artifacts are not visible via Slack.

[/only]

**Case context, screen awareness, and chat continuity**

When you chat with an agent while you have a case open, the agent automatically receives the case context. This allows for immediate, context-aware analysis without requiring you to manually provide case details. The agent can visualize the entire scope of the investigation, interpreting complex relationships between entities and identifying patterns across the case data.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

When screen awareness is active, the Agentic Assistant uses information from supported pages, such as the Cases, Issues, and Assets pages, to answer your questions. This information includes the page you're on, filters applied to the page, and data from page components such as tables. Because the assistant already has this context, you don't need to describe your screen in your prompts. When the assistant has data from your current page, an eye icon appears in the chat header. When you navigate to a different page, the assistant stops using data from the previous page and uses data from the new page instead.

[/only]

[only XSIAM]

The agent receives only data that is already displayed to you. If your conversation is focused on a specific case, that case remains the primary context, and screen details add to it rather than replace it.

[/only]

[only AGENTIX]

When screen awareness is active, the Agentic Assistant uses information from supported pages, such as the Cases and Issues pages, to answer your questions. This information includes the page you're on, filters applied to the page, and data from page components such as tables. Because the assistant already has this context, you don't need to describe your screen in your prompts. When the assistant has data from your current page, an eye icon appears in the chat header. When you navigate to a different page, the assistant stops using data from the previous page and uses data from the new page instead.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

​The agent receives only data that is already displayed to you. If your conversation is focused on a specific case, that case remains the primary context, and screen details add to it rather than replace it.

[/only]

*   When you begin a chat while viewing a case, the agent automatically receives the relevant case context.

### Note
Case data is only loaded when you send your first message. Opening the chat interface without sending a prompt does not provide the agent with the case context.

[only XSIAM AGENTIX]

* If you have not yet sent a message while viewing a case, and you switch cases:
  * If you return to a case with a previous chat history, the chat and the associated context automatically load.
  * If no chat history exists for the case, the agent automatically opens a new chat.
* If you are in the middle of a chat and switch to a different case, the Agentic Assistant asks if you want to start a new chat for the case you are viewing. If you begin a new chat and send a prompt, the case context for the new case is provided to the agent.
* Shared conversations created by Agentic Response don't appear in your chat history, and the Agentic Assistant doesn't open them automatically when you view an issue or case. Open a shared conversation from the agent card on the Resolution tab of the issue or from the agent task in the case Resolution Center.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* If you have not yet sent a message while viewing a case, and you switch cases:
  * If you return to a case with a previous chat history, the chat and the associated context automatically load.
  * If no chat history exists for the case, the agent automatically opens a new chat.
* If you are in the middle of a chat and switch to a different case, the Agentic Assistant asks if you want to start a new chat for the case you are viewing. If you begin a new chat and send a prompt, the case context for the new case is provided to the agent.

[/only]

| User action | Context status |
|---|---|
| Open chat, no message sent | No context loaded. |
| Send first message | Context for the current case is loaded. |
| Switch cases (no active chat) | No context is transferred. Agent remains 'blank.' |
| Switch cases (active chat) | Agentic Assistant suggests you start a new chat to switch the context to the new case or automatically resumes an existing chat. |
| Switch to a case with chat history | Previous chat and context are automatically resumed. |

**Chat navigation and system behavior**

[only XSIAM]

* **Navigate long responses**: If an agent's response is long, you can jump directly to the last line of the response by clicking the anchor icon.
* **Start over**: Sometimes an investigation takes a new direction, or you want to pivot to a different task. You can always open a new conversation or start a new investigation path with a new agent whenever needed.
* **Processing time**: While an agent is processing a prompt, you can type a new prompt, but you can submit it only after the previous prompt finishes processing. In a shared conversation that Agentic Response creates for an issue, you also can't submit a prompt while the agent is processing a prompt from another analyst.\
  \
  For complex actions, the system may indicate that it's taking some time. An action that runs for more than five minutes fails with a timeout error.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* **Navigate long responses**: If an agent's response is long, you can jump directly to the last line of the response by clicking the anchor icon.
* **Start over**: Sometimes an investigation takes a new direction, or you want to pivot to a different task. You can always open a new conversation or start a new investigation path with a new agent whenever needed.
* **Processing time**: While an agent is processing a prompt, you can begin typing a new prompt. However, you can only submit this new prompt once the previous one has completed its processing. For complex actions, the system may indicate that it's taking some time. Actions exceeding five minutes result in an error.

[/only]

[only AGENTIX]

* **Navigate long responses**: If an agent's response is long, you can jump directly to the last line of the response by clicking the anchor icon.
* **Start over**: Sometimes an investigation takes a new direction, or you want to pivot to a different task. You can always open a new conversation or start a new investigation path with a new agent whenever needed.
*   **Processing time**: While an agent is processing a prompt, you can type a new prompt, but you can submit it only after the previous prompt finishes processing. In a shared conversation that Agentic Response creates for an issue, you also can't submit a prompt while the agent is processing a prompt from another analyst.

    For complex actions, the system may indicate that it's taking some time. An action that runs for more than five minutes fails with a timeout error.

[/only]

**Review the execution**

JSON artifacts are created when agents create objects or retrieve information. JSON artifacts are available to provide technical context for results.

[only XSIAM XDR CLOUD-RT AGENTIX]

**Note:**
An agent's plans and results may contain inaccuracies or errors. Always review the results carefully to ensure you fully understand before proceeding.

[/only]

[only CLOUD-PM]

**Note:**
An agent's plans and results may contain inaccuracies or errors. Always review the results carefully to ensure you fully understand the action before proceeding.

[/only]

**Safeguards for chat security and control**

Cortex Agentic Assistant implements the following safeguards to ensure agent plans and executions are secure, approved, and maintains your control over critical system changes.

[only XSIAM AGENTIX]

* Agents are designed to intelligently validate their plans, ensuring that all necessary permissions are in place before any action is taken.
* Cortex Agentic Assistant clarifies ambiguous prompt intentions and blocks requests that may be exploitative or harmful, for example, to perform a malicious operation.
* Agents always require explicit approval for sensitive actions. When an automation rule triggers an agent through Agentic Response, Cortex creates a shared conversation for the issue. In a shared conversation, any user with access to the issue and the **Interact with agents** permission can approve or decline a sensitive action.
* Conversations that you start in the Agentic Assistant chat are private. Conversations that Agentic Response creates for an issue are shared, and analysts who can open the issue can view them. Cortex records all actions that agents perform in the **agentix\_agents\_actions** dataset, including who initiated each action, which action was taken, the prompt that led to it, and when it ran. For actions in a run that an automation rule triggers, the user is recorded as **Agentic Response**.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* Agents are designed to intelligently validate their plans, ensuring that all necessary permissions are in place before any action is taken.
* Cortex Agentic Assistant clarifies ambiguous prompt intentions and blocks requests that may be exploitative or harmful, for example, to perform a malicious operation.
* For any sensitive actions, agents will always require your explicit approval.
* Your conversations within the Agentic Assistant chat are private. However, for transparency and auditing purposes, Cortex audit logs record all actions performed by the agents in response to your prompts. This ensures transparency by providing a detailed, traceable record of who initiated an action, what action was taken, and when, without logging the private content of your prompts themselves.

[/only]

**Note:**
### Tip

You can quickly jump to different product pages within Cortex by typing / in the prompt area. This shortcut is a built-in navigation feature that is available even if the Cortex Agentic Assistant is disabled.
