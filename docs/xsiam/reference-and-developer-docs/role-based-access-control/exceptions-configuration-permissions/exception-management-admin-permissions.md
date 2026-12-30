# Exception Management Admin permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Exceptions Configuration permissions > Exception Management Admin permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/exception-management-admin-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/exception-management-admin-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Configure Exception Management Admin permissions in Cortex XSIAM.

Exception Management Admin controls access to the **Exception Rules** tab on the **Issue Exclusions & Exceptions** page. Exception rules differ from exclusion rules in that they define conditions under which issues are flagged as exceptions that may require approval before being acted upon, rather than being silently suppressed.

#### Navigate to the **Issue Exception & Exclusion** page

> **Note:** **Prerequisite:** Requires **Issue Exclusions** permission (at least View) to access the page. Without Issue Exclusions, the entire page is hidden.

The navigation path depends on your RBAC permissions and tenant configuration. Take one of the following paths:

* **Settings** → **Issue Exception & Exclusion**
* **Settings** → **Exception Management** → **Issue Exception & Exclusion**
* **Settings** → **Exception Configurations**

On this page you can see the following tabs:

* **Exclusion Rules:** Defines conditions (based on issue attributes, such as severity, source, category, etc.) that automatically suppress the creation or surfacing of matching issues. This is the primary mechanism for tuning out false positives and reducing issue noise.
* **Exception Rules:** Defines conditions under which issues are flagged as exceptions that may require approval before being acted upon, rather than being silently suppressed.

### Exception Management Admin permission levels

- None: No access to the **Exception Rules** tab on the **Issue Exception & Exclusion** page.
- None: No access to issue exception actions anywhere in Cortex XSIAM.
- View: Read-only access to the **Exception Rules** tab on the **Issue Exception & Exclusion** page.
- View: Users can browse the **Exception Rules** tab, view rule details (name, description, indicator conditions, BIOC indicator definitions, and filter/search the exception rules grid.
- View: No access to create or disable exception rules.
- View/Edit: Read and write access to the **Exception Rules** tab on the **Issue Exception & Exclusion** page.
- View/Edit: Users can create, edit, delete, enable, import, and duplicate exception rules
- View/Edit: Users can create issue exceptions via the **Issues** and **Cases** pages.

#### **Required and recommended permissions**

Consider adding the following permissions:

- Cases &amp; Issues: View — Exception rules are based on issue attributes. Without alert visibility, users cannot understand the context of what is being excepted. Required.
- Issue Exclusions: **View:** **Issue Exclusions** is a prerequisite. It controls access to the **Issue Exclusions and Exceptions** page. Without it, the page is hidden, and the **Exception Rules** tab cannot be reached. Required.
- Issue Exclusions: **View/Edit:** Users who manage exception rules typically also need to manage exclusion rules. Having both at View/Edit provides a complete exception management workflow.
