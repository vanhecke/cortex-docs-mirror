# Agentic Assistant security

Path: Cortex Cloud Runtime Security > Get started > Agentic AI in Cortex Cloud > Agentic Assistant security
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/get-started/agentic-ai-in-cortex-cloud/agentic-assistant-security
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/learn-about-cortex-xdr/agentic-ai-in-cortex-xdr/agentic-assistant-security
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn about how the Agentic Assistant is built using responsible AI principles.

The Agentic Assistant is built on responsible AI principles to ensure its use is safe, fair, and trustworthy. We design our AI to be transparent about its actions, accountable for its decisions, and fair in its operations, avoiding biases.

The following describes how the Agentic Assistant protects sensitive data and gives you control and understanding over its automated actions.

**Access control and permissions**

**User roles and RBAC options**

Instance and Account admins have full control over the permissions and access that users have to the Cortex Agentic Assistant. Cortex Cloud uses Role-Based Access Control (RBAC) to manage access to the chat, as well as access to view, create, edit, delete, disable, and enable Agents and Actions in the Agentic Assistant Hub.

**Action Execution Scope**

Agents can only use actions that have been assigned to them, and execution is limited to the user's existing permissions in your Cortex Cloud tenant. If a required integration is not active, its commands and any actions that wrap them will not work.

To perform actions in Slack, your Slack email must match your Cortex Cloud user email. This ensures the system can strictly follow your assigned permissions (RBAC). If you do not have the required permissions to interact with agents, the system will block the action.

**Data security and control**

**How sensitive data is protected**

Data is hosted and encrypted by default on a dedicated Google Cloud Platform (GCP) project, and is isolated and protected by your specific IAM permissions. Google's multi-tenant architecture enforces strict data separation between customers.

**User approval for sensitive actions**

Actions marked as sensitive require explicit user approval before execution and are never run automatically. This gives you final control over critical or data-modifying steps.

**Data user policy**

Your prompts and outputs are processed only to generate the immediate response. They are not collected for model training or shared with third parties.

**Data residency**

All prompts and responses stay inside that region’s compute boundary, aligning with modern data-residency practices.

**Transparency**

**How the Cortex Agentic Assistant maintains transparency**

You can view JSON artifacts created during the plan execution, when data was retrieved or an object was created.

All actions an agent takes are saved in an audit dataset. You can see which agent ran which action, and which user invoked it.

In addition, all chat logs and actions initiated via Slack are stored in the Cortex Cloud database and labelled with a specific Slack prefix or metadata tag.
