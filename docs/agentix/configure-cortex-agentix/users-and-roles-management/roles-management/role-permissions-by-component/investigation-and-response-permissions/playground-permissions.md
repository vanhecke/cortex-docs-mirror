# Playground permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Investigation and Response permissions > Playground permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/investigation-and-response-permissions/playground-permissions
Products: cortex-agentix
Summary: Configure Cortex AgentiX Playground permissions for testing automation commands, scripts, playbooks, and integrations.
Controls Playground **Investigation & Response** → **Automation** → **Playground**, which is a testing environment for commands and scripts that is not connected to a live (active) investigation. For more information, see [Use the War Room in an investigation](../../../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/use-the-war-room-in-an-investigation.md).

| Permission | Description | Roles Example |
| --- | --- | --- |
| None | Users cannot access the **Playground** page and cannot test commands, scripts, and integrations. | SOC Tier-1 analysts: Do not need Playground access for basic triage. |
| View/Edit | Users can access the **Playground** page and can test commands, scripts, and integrations. | SOC Tier 2 and 3 Analysts, Security Engineers, and Security Admins: Benefit from playground access for testing and learning. |

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Scripts | Enabled | Strongly recommended to see the scripts being tested. |
| Playbooks | Enabled | Strongly recommended to test playbook commands in context. |
| Cases & Issues | View | Recommended, as commands reference case data. |
| Query Center | View | Recommended for XQL query testing. |
