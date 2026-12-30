# Exception Management Admin permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Exceptions Configuration permissions > Exception Management Admin permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/exceptions-configuration-permissions/exception-management-admin-permissions
Products: cortex-agentix
Summary: Configure Exception Management Admin permissions in Cortex AgentiX.
Exception Management Admin controls access to the **Exception Rules** tab on the **Issue Exclusions and Exceptions** page under **Settings** → **Issue Exception & Exclusion**. Exception rules differ from exclusion rules in that they define conditions under which issues are flagged as exceptions that may require approval before being acted upon, rather than being silently suppressed.

> **Note:** Requires **Issue Exclusions** permission (at least View) to access the page. Without Issue Exclusions, the entire page is hidden.

- None: No access to the **Exceptions Rules** tab on the **All Issue Exception & Exclusion Rules** page. — SOC Tier-1 Analyst: Should escalate false positives rather than create an exception.
- View: Read-only access to the Exception Rules tab on the**All Issue Exception & Exclusion Rules** page. Users can browse Exception Rules, view rule details including BIOC indicator definitions, and filter/search the exception rules grid, but cannot create, edit, or delete exception rules. — SOC Tier-2 Analyst and Threat Hunter: Should reference existing exceptions during investigations or understand filtered activity.
- View/Edit: SOC Tier-3 Analyst: Create exception rules for validated false positives.
- View/Edit: Security Engineer: Manage exception rules as part of tuning.

**Required and recommended permissions**

Consider adding the following permissions:

- Cases & Issues: View — Exception rules are based on issue attributes. Without alert visibility, users cannot understand the context of what is being excepted. Required.
- Issue Exclusions: View: Issue Exclusions is a prerequisite. Controls access to the **All Issue Exclusions and Exceptions** page. Without it, the page is hidden, and the Exception Rules tab cannot be reached. Required.
- Issue Exclusions: View/Edit: Users who manage exception rules typically also need to manage exclusion rules. Having both at View/Edit provides a complete exception management workflow.
