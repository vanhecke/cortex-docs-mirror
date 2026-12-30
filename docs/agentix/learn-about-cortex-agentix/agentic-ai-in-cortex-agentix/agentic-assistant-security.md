# Agentic Assistant security

Path: Cortex AgentiX Documentation > Learn about Cortex AgentiX > Agentic AI in Cortex AgentiX > Agentic Assistant security
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/agentic-assistant-security
Products: cortex-agentix
Summary: Learn how the Agentic Assistant protects data through RBAC, approvals, regional processing, and action auditing in Cortex AgentiX.
The Agentic Assistant is built on responsible AI principles to ensure it is safe, fair, and trustworthy. We design our AI to be transparent about its actions, accountable for its decisions, and fair in its operations, avoiding biases.

The following describes how the Agentic Assistant protects sensitive data and gives you control and understanding over its automated actions.

### Access control and permissions

#### **User roles and RBAC options**

Instance and Account admins control user access to the Cortex Agentic Assistant. Cortex AgentiX uses role-based access control (RBAC) to govern chat access and permissions to view, create, edit, delete, enable, and disable agents and actions in the Agentic Assistant Hub.

In a shared conversation created by Agentic Response, you need the **Interact with agents** permission to send messages and to approve or decline sensitive actions. Without this permission, you can read the conversation, but you can't send messages or respond to approval requests in the conversation.

### **Action Execution Scope**

Agents can only use assigned actions. Execution is limited to the user's existing permissions in your Cortex AgentiX tenant. If a required integration is inactive, its commands and actions that use it do not work.

When an automation rule triggers an agent through Agentic Response, the agent runs with administrator permissions, limited to the actions assigned to the agent. Sensitive actions still require a user's approval. Follow-up messages in the shared conversation run with the permissions of the user who sends them.

To perform actions in Slack, your Slack email must match your Cortex AgentiX user email. This ensures the system follows your assigned RBAC permissions. The system blocks actions when you lack the required permissions.

### Data security and control

**How sensitive data is protected**

Data is hosted and encrypted by default in a dedicated Google Cloud Platform (GCP) project. Your IAM permissions isolate and protect the data. Google's multi-tenant architecture enforces strict data separation between customers.

**User approval for sensitive actions**

Sensitive actions require explicit user approval before execution. They never run automatically. This gives you final control over critical or data-modifying steps.

When an automation rule triggers an agent, approval requests appear in the case **Resolution Center** and in the shared conversation. Any user with the **Interact with agents** permission can approve or deny the action.

**Data user policy**

Prompts and outputs are processed only to generate the immediate response. They are not collected for model training or shared with third parties.

**Data residency**

All prompts and responses stay within the region's compute boundary.

### Transparency

You can view JSON artifacts created when data was retrieved, or an object was created.

### Auditing

All actions an agent takes are saved in the **agentix_agents_actions** dataset. The audit log provides comprehensive visibility into each event, tracking key details such as the acting agent, user and prompt context, model specifications, inputs, and execution telemetry.

When an automation rule triggers an agent, actions in the automated run record the user as **Agentic Response**, with no user role, and the user prompt is the prompt defined in the rule. Actions that run from a follow-up message in the shared conversation record the user who sent the message and their user role.

Chat logs and Slack-initiated actions are stored in the Cortex AgentiX database. They include a Slack prefix or metadata tag.
