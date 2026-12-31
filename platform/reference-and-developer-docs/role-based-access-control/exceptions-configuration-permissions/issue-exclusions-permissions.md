# Issue Exclusions permissions
> Configure Issue Exclusions permissions in Cortex.
Applies to: XSIAM XDR
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/issue-exclusions-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/issue-exclusions-permissions

Issue Exclusions permissions control access to the following:

* Access to the **Issue Exception & Exclusion** page or the standalone **Issue Exclusion** page.
* Viewing, creating, and managing issue exclusion rules on the **Issue Exception & Exclusion** page or the standalone **Issue Exclusion** page
* Creating issue exclusions when resolving issues via the **Issues** or **Cases** pages.
* Excluding individual or bulk issues when working with cases and issues via the **Issues** or **Cases** pages.

**Note:**
The following permissions are also controlled by the the **Exclude Single Issues** sub-permission under **Cases and Issues** permissions.

* Excluding issues from the **Cases** and **Issues** pages right-click menu
* Excluding issues from the **Issues & Insights** table in a case.

The **Exclude Single Issues** sub-permission is selected by default for all built-in and custom roles that have **View/Edit** permission for **Cases & Issues**. To restrict these actions, deselect the sub-permission. For more information, see [Cases and Issues permissions](../cases-and-issues-permissions.md).

### Access the **Issue Exception & Exclusion** page

Depending on your RBAC permissions, access to the **Issue Exception & Exclusion** page varies. This is a combined page that lists Exclusion Rules and Exception Rules. Users require both sets of permissions to see this page.

| Page | Required permissions |
|---|---|
| Combined **Issue Exception &#x26; Exclusion** | View or View/Edit permissions for **Issue Exclusions.**; View or View/Edit permissions for **Exception Management Admin.** |
| Standalone **Issue Exclusions** | View or View/Edit permissions for **Issue Exclusions.**; No permissions for **Exception Management Admin.** |

**Note:**
Users with only **Exception Management Admin** cannot access the page.

#### Navigate to the **Issue Exception & Exclusion** page

The navigation path depends on your RBAC permissions and tenant configuration. Take one of the following paths:

* **Settings** → **Issue Exception & Exclusion**
* **Settings** → **Exception Management** → **Issue Exception & Exclusion**
* **Settings** → **Exception Configurations**

On this page you can see the following tabs:

* **Exclusion Rules:** Defines conditions (based on issue attributes, such as severity, source, category, etc.) that automatically suppress the creation or surfacing of matching issues. This is the primary mechanism for tuning out false positives and reducing issue noise.
* **Exception Rules:** Defines conditions under which issues are flagged as exceptions that may require approval before being acted upon, rather than being silently suppressed.

### Issue Exclusion permission levels

| Permission | Description | Roles Example |
|---|---|---|
| None | No access to the **Issue Exception &#x26; Exclusion** or **Issue Exclusions** page.; No access to issue exclusion actions anywhere in Cortex. | SOC Tier-1 Analyst: Should escalate false positives rather than create exclusions. |
| View | Read-only access to the **Issue Exception &#x26; Exclusion** or **Issue Exclusions** page.; Users can browse the **Exclusion Rules** tab, view rule details (name, description, indicator conditions, BIOC indicators, status, modification time), search and filter rules, and export data.; No access to create new rules, edit existing rules, delete rules, or enable/disable rules on either tab.; No access to issue exclusion actions during case resolution or in the issues and cases pages. | SOC Tier-2 Analyst and Threat Hunter: Should reference existing exclusions during investigations or understand filtered activity. |
| View/Edit | Read and write access to the **Issue Exception &#x26; Exclusion** or **Issue Exclusions** page.; Users can create, edit, delete, enable, import, and duplicate exclusion rules.; Users can create issue exclusion during case resolution.; Users can exclude single or bulk issues via the **Issues** and **Cases** pages. | SOC Tier-3 Analyst: Create exclusions for validated false positives.; Security Engineer: Manage exclusion rules as part of tuning. |

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
|---|---|---|
| Cases &#x26; Issues | View or View/Edit | **View:** Exclusion rules are based on issue attributes. Without issue visibility, users cannot understand the context of what is being excluded.; **View/Edit:** Users manage issues and create exclusions directly from issue context menus or during resolution. Analysts typically create issue exclusions directly when investigating an issue. To right-click and exclude an issue, the user must have View/Edit permissions. Strongly recommended. |
| Exception Management Admin | View or View/Edit | **View:** Users have access to the Combined **Issue Exception &#x26; Exclusion page** and can browse exclusion rules but cannot see details of the rules.; **View/Edit:** Users have access to the Combined **Issue Exception &#x26; Exclusion page** and can browse, manage and create exception rules. Users who manage exclusion rules typically also need to manage exception rules to complete the exception management workflow. Strongly recommended. |
| Detection Rules | View | Recommended to view related IOC/BIOC detection rules to understand what triggers the issues being excluded. |
| Agent Profiles | View | Recommended to view endpoint profiles for scoping exclusions to specific endpoint groups. |
| Global Exceptions | View | Strongly recommended to view global exception policies to understand the full exclusion landscape and avoid conflicts. |
| Query Center | View | Recommended to run XQL queries to validate exclusion impact and verify suppressed issues. |
