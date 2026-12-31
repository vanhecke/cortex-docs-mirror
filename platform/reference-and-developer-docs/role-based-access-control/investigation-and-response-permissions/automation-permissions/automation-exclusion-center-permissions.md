# Automation Exclusion Center permissions
> Manage Cortex automation exclusions for commands, scripts, and remediation.
Applies to: XSIAM XDR AGENTIX
Other versions: XDR `../automation-permissions-1/automation-exclusion-center-permissions.md`
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/automation-exclusion-center-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/automation-exclusion-center-permissions, cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/investigation-and-response-permissions/automation-exclusion-center-permissions

Controls access to the Automation Exclusion Center (**Settings** → **Configurations** → **Automation** → **Automation Exclusion Center**), which prevents a command or script from a remediation action. For more information, see [Automation Exclusion Center](../../../../configure-cortex-xsiam/automations/automation-exclusion-center.md).

| Permission | Description | Roles Example |
|---|---|---|
| None | Cannot access the Automation Exclusion Center, view any exclusion policies, or view excluded assets. | SOC Tier 1: Do not need to view exclusion policies or excluded assets. |
| View | Can access the Automation Exclusion Center (read-only), view exclusion policies, excluded assets and counts, and view policy compliance status. | SOC Tier 2 and 3 Analysts and Threat Hunters: Need View access to help understand automation behavior. |
| View/Edit | All View capabilities, plus create new exclusion policies, edit existing policies, delete policies, manage asset exclusions, and update policy rules. | Security Engineers: Need to configure automation behavior and permissions. |

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
|---|---|---|
| Playbooks | Enabled | Strongly recommended to understand which playbooks are impacted by exclusions. |
| Scripts | Enabled | Strongly recommended for Playbooks; exclusions may reference scripts. |
| Cases & Issues | View or View/Edit | Exclusions applied to cases (need context). View/Edit Recommended to trigger playbooks. Helps manage exclusions effectively. Strongly recommended. |
