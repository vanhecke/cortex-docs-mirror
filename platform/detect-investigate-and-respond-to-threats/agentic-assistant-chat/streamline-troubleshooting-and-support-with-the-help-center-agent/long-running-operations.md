# Long-running operations
> Learn how the Cortex Help Center agent uses long-running operations to perform in-depth technical analysis in the background, track real-time progress, and automatically draft support cases.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/agentic-assistant-chat/streamline-troubleshooting-and-support-with-the-help-center-agent/long-running-operations, cortex-xdr/detect-investigate-and-respond-to-threats/agentic-assistant-chat/streamline-troubleshooting-and-support-with-the-help-center-agent/long-running-operations, cortex-cloud-posture-management/agentic-assistant/streamline-troubleshooting-and-support-with-the-help-center-agent/long-running-operations, cortex-cloud-runtime-security/agentic-assistant-chat/agentic-assistant-chat/streamline-troubleshooting-and-support-with-the-help-center-agent/long-running-operations, cortex-agentix/detect-investigate-and-respond-to-threats/agentic-assistant-chat/streamline-troubleshooting-and-support-with-the-help-center-agent/long-running-operations

Long-running operations allow the Help Center agent to perform in-depth diagnostic analysis and gather technical logs to investigate complex issues. Depending on the situation, the agent uses these diagnostics to identify and resolve problems directly within your chat session, or to collect the technical evidence needed for a support case if further escalation is required. The agent manages these extended operations in the background, keeping you updated on progress while letting you focus on other tasks.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Approval for long-running operations and estimated timeframe

[/only]

[only AGENTIX]

### Approve long-running Help Center agent operations

[/only]

When the agent determines that a diagnostic check or log collection task requires extended time, it presents a detailed plan and prompts you for explicit approval before executing the operation.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Locked state

[/only]

[only AGENTIX]

### Locked chat sessions during long-running operations

[/only]

While the operation is running, the chat session enters a locked state. In this state, the session will not accept new prompts until the active operation finishes, fails, or is stopped.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Stop control

[/only]

[only AGENTIX]

### Stop a long-running Help Center agent operation

[/only]

If you click **Stop**, the agent stops executing the long-running operation. If you stop a long-running operation, no notification is sent to email or the Notification Center. After a long-running operation is stopped, fails, or completes, the chat session is no longer locked and you can interact with the agent.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Completion notifications

[/only]

[only AGENTIX]

### Get notified when long-running operations complete

[/only]

When the agent completes the long-running operation or encounters an error, an automated email notification is sent containing a link back to the specific chat session.
