# Issue Exclusions permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Exceptions Configuration permissions > Issue Exclusions permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/issue-exclusions-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/issue-exclusions-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Configure Issue Exclusions permissions in Cortex XSIAM.

Issue Exclusions permissions control access to the following:

* Access to the **Issue Exception & Exclusion** page or the standalone **Issue Exclusion** page.
* Viewing, creating, and managing issue exclusion rules on the **Issue Exception & Exclusion** page or the standalone **Issue Exclusion** page
* Creating issue exclusions when resolving issues via the **Issues** or **Cases** pages.
* Excluding individual or bulk issues when working with cases and issues via the **Issues** or **Cases** pages.

> **Note:** The following permissions are also controlled by the the **Exclude Single Issues** sub-permission under **Cases and Issues** permissions.
>
> **Note:** * Excluding issues from the **Cases** and **Issues** pages right-click menu
> * Excluding issues from the **Issues & Insights** table in a case.
>
> **Note:** The **Exclude Single Issues** sub-permission is selected by default for all built-in and custom roles that have **View/Edit** permission for **Cases & Issues**. To restrict these actions, deselect the sub-permission. For more information, see [Cases and Issues permissions](../cases-and-issues-permissions.md).

### Access the **Issue Exception & Exclusion** page

Depending on your RBAC permissions, access to the **Issue Exception & Exclusion** page varies. This is a combined page that lists Exclusion Rules and Exception Rules. Users require both sets of permissions to see this page.

- Combined **Issue Exception & Exclusion**: View or View/Edit permissions for **Issue Exclusions.**
- Combined **Issue Exception & Exclusion**: View or View/Edit permissions for **Exception Management Admin.**
- Standalone **Issue Exclusions**: View or View/Edit permissions for **Issue Exclusions.**
- Standalone **Issue Exclusions**: No permissions for **Exception Management Admin.**

> **Note:** Users with only **Exception Management Admin** cannot access the page.

#### Navigate to the **Issue Exception & Exclusion** page

The navigation path depends on your RBAC permissions and tenant configuration. Take one of the following paths:

* **Settings** → **Issue Exception & Exclusion**
* **Settings** → **Exception Management** → **Issue Exception & Exclusion**
* **Settings** → **Exception Configurations**

On this page you can see the following tabs:

* **Exclusion Rules:** Defines conditions (based on issue attributes, such as severity, source, category, etc.) that automatically suppress the creation or surfacing of matching issues. This is the primary mechanism for tuning out false positives and reducing issue noise.
* **Exception Rules:** Defines conditions under which issues are flagged as exceptions that may require approval before being acted upon, rather than being silently suppressed.

### Issue Exclusion permission levels

- None: No access to the **Issue Exception & Exclusion** or **Issue Exclusions** page.
- None: No access to issue exclusion actions anywhere in Cortex XSIAM.
- View: Read-only access to the **Issue Exception & Exclusion** or **Issue Exclusions** page.
- View: Users can browse the **Exclusion Rules** tab, view rule details (name, description, indicator conditions, BIOC indicators, status, modification time), search and filter rules, and export data.
- View: No access to create new rules, edit existing rules, delete rules, or enable/disable rules on either tab.
- View: No access to issue exclusion actions during case resolution or in the issues and cases pages.
- View/Edit: Read and write access to the **Issue Exception & Exclusion** or **Issue Exclusions** page.
- View/Edit: Users can create, edit, delete, enable, import, and duplicate exclusion rules.
- View/Edit: Users can create issue exclusion during case resolution.
- View/Edit: Users can exclude single or bulk issues via the **Issues** and **Cases** pages.

**Required and recommended permissions**

Consider adding the following permissions:

- Cases &amp; Issues: **View:** Exclusion rules are based on issue attributes. Without issue visibility, users cannot understand the context of what is being excluded.
- Cases &amp; Issues: **View/Edit:** Users manage issues and create exclusions directly from issue context menus or during resolution. Analysts typically create issue exclusions directly when investigating an issue. To right-click and exclude an issue, the user must have View/Edit permissions. Strongly recommended.
- Exception Management Admin: **View:** Users have access to the Combined **Issue Exception & Exclusion page** and can browse exclusion rules but cannot see details of the rules.
- Exception Management Admin: **View/Edit:** Users have access to the Combined **Issue Exception & Exclusion page** and can browse, manage and create exception rules.
- Detection Rules: View — Recommended to view related IOC/BIOC detection rules to understand what triggers the issues being excluded.
- Agent Profiles: View — Recommended to view endpoint profiles for scoping exclusions to specific endpoint groups.
- Global Exceptions: View — Strongly recommended to view global exception policies to understand the full exclusion landscape and avoid conflicts.
- Query Center: View — Recommended to run XQL queries to validate exclusion impact and verify suppressed issues.
