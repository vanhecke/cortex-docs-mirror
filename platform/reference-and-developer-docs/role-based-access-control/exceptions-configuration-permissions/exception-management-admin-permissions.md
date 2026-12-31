# Exception Management Admin permissions
> Configure Exception Management Admin permissions in Cortex.
Applies to: XSIAM XDR
Other versions: AGENTIX `../../../configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/exceptions-configuration-permissions/exception-management-admin-permissions.md`
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/exception-management-admin-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/exception-management-admin-permissions

Exception Management Admin controls access to the **Exception Rules** tab on the **Issue Exclusions & Exceptions** page. Exception rules differ from exclusion rules in that they define conditions under which issues are flagged as exceptions that may require approval before being acted upon, rather than being silently suppressed.

#### Navigate to the **Issue Exception & Exclusion** page

**Note:**
**Prerequisite:** Requires **Issue Exclusions** permission (at least View) to access the page. Without Issue Exclusions, the entire page is hidden.

The navigation path depends on your RBAC permissions and tenant configuration. Take one of the following paths:

* **Settings** → **Issue Exception & Exclusion**
* **Settings** → **Exception Management** → **Issue Exception & Exclusion**
* **Settings** → **Exception Configurations**

On this page you can see the following tabs:

* **Exclusion Rules:** Defines conditions (based on issue attributes, such as severity, source, category, etc.) that automatically suppress the creation or surfacing of matching issues. This is the primary mechanism for tuning out false positives and reducing issue noise.
* **Exception Rules:** Defines conditions under which issues are flagged as exceptions that may require approval before being acted upon, rather than being silently suppressed.

### Exception Management Admin permission levels

| Permission | Description | Roles Example |
|---|---|---|
| None | No access to the **Exception Rules** tab on the **Issue Exception &#x26; Exclusion** page.; No access to issue exception actions anywhere in Cortex. | SOC Tier-1 Analyst: Should escalate false positives rather than create an exception. |
| View | Read-only access to the **Exception Rules** tab on the **Issue Exception &#x26; Exclusion** page.; Users can browse the **Exception Rules** tab, view rule details (name, description, indicator conditions, BIOC indicator definitions, and filter/search the exception rules grid.; No access to create or disable exception rules. | SOC Tier-2 Analyst and Threat Hunter: Should reference existing exceptions during investigations or understand filtered activity. |
| View/Edit | Read and write access to the **Exception Rules** tab on the **Issue Exception &#x26; Exclusion** page.; Users can create, edit, delete, enable, import, and duplicate exception rules; Users can create issue exceptions via the **Issues** and **Cases** pages. | SOC Tier-3 Analyst: Create exception rules for validated false positives.; Security Engineer: Manage exception rules as part of tuning. |

#### **Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
|---|---|---|
| Cases &#x26; Issues | View | Exception rules are based on issue attributes. Without alert visibility, users cannot understand the context of what is being excepted. Required. |
| Issue Exclusions | View or View/Edit | **View:** **Issue Exclusions** is a prerequisite. It controls access to the **Issue Exclusions and Exceptions** page. Without it, the page is hidden, and the **Exception Rules** tab cannot be reached. Required.; **View/Edit:** Users who manage exception rules typically also need to manage exclusion rules. Having both at View/Edit provides a complete exception management workflow. |
