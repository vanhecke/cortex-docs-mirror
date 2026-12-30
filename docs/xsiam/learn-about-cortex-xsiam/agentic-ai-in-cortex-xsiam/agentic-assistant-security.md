# Agentic Assistant security

Path: Cortex XSIAM Documentation > Learn about Cortex XSIAM > Agentic AI in Cortex XSIAM > Agentic Assistant security
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/learn-about-cortex-xsiam/agentic-ai-in-cortex-xsiam/agentic-assistant-security
Products: cortex-xsiam, agentic-ai, licensing, onboarding
Summary: Learn about how the Agentic Assistant is built using responsible AI principles in Cortex XSIAM.
The Agentic Assistant is built on responsible AI principles to ensure its use is safe, fair, and trustworthy. We design our AI to be transparent about its actions, accountable for its decisions, and fair in its operations, avoiding biases.

The following describes how the Agentic Assistant protects sensitive data and gives you control and understanding over its automated actions.

### **Access control and permissions**

**User roles and RBAC options**

Instance and Account admins control user access to Cortex Agentic Assistant. Cortex XSIAM uses role-based access control (RBAC) to govern chat access and permissions to view, create, edit, delete, enable, and disable agents and actions in the Agentic Assistant Hub.

In a shared conversation created by Agentic Response, you need the **Interact with agents** permission to send messages and to approve or decline sensitive actions. Without this permission, you can read the conversation, but you can't send messages or respond to approval requests in the conversation.

**Action Execution Scope**

Agents can only use actions assigned to them, and execution is limited to the user's existing permissions in your Cortex XSIAM tenant. If a required integration is not active, its commands and any actions that use them do not work.

When an automation rule triggers an agent through Agentic Response, the agent runs with administrator permissions, limited to the actions assigned to the agent. Sensitive actions still require a user's approval. Follow-up messages in the shared conversation run with the permissions of the user who sends them.

To perform actions in Slack, your Slack email must match your Cortex XSIAM user email. This ensures the system can strictly follow your assigned permissions (RBAC). If you do not have the required permissions to interact with agents, the system will block the action.

### **Data security and control**

**How sensitive data is protected**

Data is hosted and encrypted by default on a dedicated Google Cloud Platform (GCP) project, and is isolated and protected by your specific IAM permissions. Google's multi-tenant architecture enforces strict data separation between customers.

**User approval for sensitive actions**

Actions marked as sensitive require explicit user approval before execution and are never run automatically. This gives you final control over critical or data-modifying steps.

When an automation rule triggers an agent, approval requests appear in the case **Resolution Center** and in the shared conversation. Any user with the **Interact with agents** permission can approve or deny the action.

**Data user policy**

Your prompts and outputs are processed only to generate the immediate response. They are not collected for model training or shared with third parties.

**Data residency**

All prompts and responses stay inside that region’s compute boundary, aligning with modern data-residency practices.

### **Transparency**

You can view JSON artifacts created during plan execution, when data was retrieved, or when an object was created.

### Auditing

All actions an agent takes are saved in the **agentix_agents_actions** dataset. The audit log provides comprehensive visibility into each event, tracking key details such as the acting agent, user and prompt context, model specifications, inputs, and execution telemetry.

When an automation rule triggers an agent, actions in the automated run record the user as **Agentic Response**, with no user role, and the user prompt is the prompt defined in the rule. Actions that run from a follow-up message in the shared conversation record the user who sent the message and their user role.

In addition, all chat logs and actions initiated via Slack are stored in the Cortex XSIAM database and labelled with a specific Slack prefix or metadata tag.
