# Long-running operations

Path: Cortex AgentiX Documentation > Detect, Investigate, and Respond to Threats > Agentic Assistant chat > Streamline troubleshooting and support with the Help Center agent > Long-running operations
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/agentic-assistant-chat/streamline-troubleshooting-and-support-with-the-help-center-agent/long-running-operations
Products: cortex-agentix
Summary: Learn how the Cortex AgentiX Help Center agent runs long-running diagnostics, tracks progress, and drafts support cases for complex issues.
Long-running operations allow the Help Center agent to perform in-depth diagnostic analysis and gather technical logs to investigate complex issues. Depending on the situation, the agent uses these diagnostics to identify and resolve problems directly within your chat session, or to collect the technical evidence needed for a support case if further escalation is required. The agent manages these extended operations in the background, keeping you updated on progress while letting you focus on other tasks.

***

### Approve long-running Help Center agent operations

When the agent determines that a diagnostic check or log collection task requires extended time, it presents a detailed plan and prompts you for explicit approval before executing the operation.

### Locked chat sessions during long-running operations

While the operation is running, the chat session enters a locked state. In this state, the session will not accept new prompts until the active operation finishes, fails, or is stopped.

### Stop a long-running Help Center agent operation

If you click **Stop**, the agent stops executing the long-running operation. If you stop a long-running operation, no notification is sent to email or the Notification Center. After a long-running operation is stopped, fails, or completes, the chat session is no longer locked and you can interact with the agent.

### Get notified when long-running operations complete

When the agent completes the long-running operation or encounters an error, an automated email notification is sent containing a link back to the specific chat session.
