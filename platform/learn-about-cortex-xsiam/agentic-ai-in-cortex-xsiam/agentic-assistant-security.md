# Agentic Assistant security
> Learn about how the Agentic Assistant is built using responsible AI principles in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: agentic-ai, licensing, onboarding
src: cortex-xsiam/learn-about-cortex-xsiam/agentic-ai-in-cortex-xsiam/agentic-assistant-security, cortex-xdr/learn-about-cortex-xdr/agentic-ai-in-cortex-xdr/agentic-assistant-security, cortex-cloud-posture-management/get-started/agentic-ai-in-cortex-cloud/agentic-assistant-security, cortex-cloud-runtime-security/get-started/agentic-ai-in-cortex-cloud/agentic-assistant-security, data-security-documentation/agentic-ai-and-cortex-agentic-assistant/agentic-assistant-security, cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/agentic-assistant-security

The Agentic Assistant is built on responsible AI principles to ensure its use is safe, fair, and trustworthy. We design our AI to be transparent about its actions, accountable for its decisions, and fair in its operations, avoiding biases.

The following describes how the Agentic Assistant protects sensitive data and gives you control and understanding over its automated actions.

### **Access control and permissions**

**User roles and RBAC options**

[only XSIAM AGENTIX]

Instance and Account admins control user access to Cortex Agentic Assistant. Cortex uses role-based access control (RBAC) to govern chat access and permissions to view, create, edit, delete, enable, and disable agents and actions in the Agentic Assistant Hub.

In a shared conversation created by Agentic Response, you need the **Interact with agents** permission to send messages and to approve or decline sensitive actions. Without this permission, you can read the conversation, but you can't send messages or respond to approval requests in the conversation.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Instance and Account admins have full control over the permissions and access that users have to the Cortex Agentic Assistant. Cortex uses Role-Based Access Control (RBAC) to manage access to the chat, as well as access to view, create, edit, delete, disable, and enable Agents and Actions in the Agentic Assistant Hub.

[/only]

[only DSPM]

Instance and Account admins have full control over the permissions and access that users have to the Cortex Agentic Assistant. Cortex Data Security uses Role-Based Access Control (RBAC) to manage access to the chat, as well as access to view, create, edit, delete, disable, and enable Agents and Actions in the Agents Hub.

[/only]

**Action Execution Scope**

[only XSIAM]

Agents can only use actions assigned to them, and execution is limited to the user's existing permissions in your Cortex XSIAM tenant. If a required integration is not active, its commands and any actions that use them do not work.

[/only]

[only AGENTIX]

Agents can only use assigned actions. Execution is limited to the user's existing permissions in your Cortex AgentiX tenant. If a required integration is inactive, its commands and actions that use it do not work.

[/only]

[only XSIAM AGENTIX]

When an automation rule triggers an agent through Agentic Response, the agent runs with administrator permissions, limited to the actions assigned to the agent. Sensitive actions still require a user's approval. Follow-up messages in the shared conversation run with the permissions of the user who sends them.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

Agents can only use actions that have been assigned to them, and execution is limited to the user's existing permissions in your Cortex tenant. If a required integration is not active, its commands and any actions that wrap them will not work.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

To perform actions in Slack, your Slack email must match your Cortex user email. This ensures the system can strictly follow your assigned permissions (RBAC). If you do not have the required permissions to interact with agents, the system will block the action.

[/only]

[only AGENTIX]

To perform actions in Slack, your Slack email must match your Cortex AgentiX user email. This ensures the system follows your assigned RBAC permissions. The system blocks actions when you lack the required permissions.

[/only]

### **Data security and control**

**How sensitive data is protected**

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

Data is hosted and encrypted by default on a dedicated Google Cloud Platform (GCP) project, and is isolated and protected by your specific IAM permissions. Google's multi-tenant architecture enforces strict data separation between customers.

[/only]

[only AGENTIX]

Data is hosted and encrypted by default in a dedicated Google Cloud Platform (GCP) project. Your IAM permissions isolate and protect the data. Google's multi-tenant architecture enforces strict data separation between customers.

[/only]

**User approval for sensitive actions**

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

Actions marked as sensitive require explicit user approval before execution and are never run automatically. This gives you final control over critical or data-modifying steps.

[/only]

[only AGENTIX]

Sensitive actions require explicit user approval before execution. They never run automatically. This gives you final control over critical or data-modifying steps.

[/only]

[only XSIAM AGENTIX]

When an automation rule triggers an agent, approval requests appear in the case **Resolution Center** and in the shared conversation. Any user with the **Interact with agents** permission can approve or deny the action.

[/only]

**Data user policy**

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

Your prompts and outputs are processed only to generate the immediate response. They are not collected for model training or shared with third parties.

[/only]

[only AGENTIX]

Prompts and outputs are processed only to generate the immediate response. They are not collected for model training or shared with third parties.

[/only]

**Data residency**

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

All prompts and responses stay inside that region’s compute boundary, aligning with modern data-residency practices.

[/only]

[only AGENTIX]

All prompts and responses stay within the region's compute boundary.

[/only]

### **Transparency**

[only XSIAM]

You can view JSON artifacts created during plan execution, when data was retrieved, or when an object was created.

[/only]

[only AGENTIX]

You can view JSON artifacts created when data was retrieved, or an object was created.

[/only]

[only XSIAM AGENTIX]

### Auditing

All actions an agent takes are saved in the **agentix\_agents\_actions** dataset. The audit log provides comprehensive visibility into each event, tracking key details such as the acting agent, user and prompt context, model specifications, inputs, and execution telemetry.

When an automation rule triggers an agent, actions in the automated run record the user as **Agentic Response**, with no user role, and the user prompt is the prompt defined in the rule. Actions that run from a follow-up message in the shared conversation record the user who sent the message and their user role.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

**How the Cortex Agentic Assistant maintains transparency**

[/only]

[only XDR CLOUD-PM CLOUD-RT]

You can view JSON artifacts created during the plan execution, when data was retrieved or an object was created.

[/only]

[only DSPM]

You can see how the agent reaches its answer. Click the down arrow next to Plan, to view how the user input was interpreted, the planned steps, and the actions used. You can view JSON artifacts created during the plan execution, when data was retrieved or an object was created.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

All actions an agent takes are saved in an audit dataset. You can see which agent ran which action, and which user invoked it.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

In addition, all chat logs and actions initiated via Slack are stored in the Cortex database and labelled with a specific Slack prefix or metadata tag.

[/only]

[only AGENTIX]

Chat logs and Slack-initiated actions are stored in the Cortex AgentiX database. They include a Slack prefix or metadata tag.

[/only]
