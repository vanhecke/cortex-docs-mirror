# Help permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Help permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/help-permissions
Products: cortex-agentix
Summary: Configure Cortex AgentiX permissions for creating support cases, attaching troubleshooting artifacts, and contacting support.
Allows users to create, view, and manage technical support cases by going to **Help** → **In-App Help Center**.

For more information, see [In-product support case creation](../../../../reference-and-developer-docs/troubleshoot/in-product-support-case-creation.md).

> **Warning:** The tenant must have an active support contract, and the user must have CSP portal access.

- None: The user can't submit support cases. — 
- View/Edit: Creating new support cases with Palo Alto Networks support.
- View/Edit: Attaching files and recordings to support tickets.
- View/Edit: Recording browser sessions for troubleshooting.

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Agents (Cortex Agentic Assistant) | View/Edit | Enables agent-related permissions within the support case form. When present, it allows the user to include the agent context in support tickets. Recommended. |
| Cases & Issues | View | Recommended to enable users to reference and attach issue/case context when submitting support cases about detection issues. |
