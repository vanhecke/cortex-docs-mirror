---
description: >-
  Manage report template sharing, role permissions, ownership, generated report
  access, and scoped data in Cortex AgentiX.
tags:
  - cortex-agentix
---

# Manage access to report templates

Review the following:

* [Manage access to objects]()

The **Report Templates** page serves as the central repository where you can view, create, and modify report templates for your reports. By using object-level access, you can ensure that custom (user-defined) report templates, such as those used for specialized department metrics or sensitive internal audits, are only accessible to authorized users and user groups. Your access is determined by your role permissions combined with report template ownership; you can only interact with report templates where you are the Owner, report templates explicitly shared with you (or your user group), or report templates marked as **Public**. By default, newly created report templates are **Restricted**.

{% hint style="warning" %}
### Prerequisite

*   **Configure tenant-level settings**: An administrator must first establish the sharing framework under **Settings** → **Configurations** → **Access Management** → **Objects**.

    The configuration of these settings defines the authorized sharing workflows for all custom objects, including report templates:

    * **Owners can Share objects they created**: Grants owners the ability to share report templates with specific users, user groups, and API keys. This enables the Share option in the right-click menu for any report template listed on the **Report Templates** page.
    * **Owners and editors can change the general access**: Allows owners and any user with Editor access to manage **General access** (**Public** vs. **Restricted**). In this case, the **Share** option is removed from the report template menu on the **Report Templates** page and is replaced with the **Manage Access** option.
    * **Default access for newly created objects**: New report templates follow the access level defined in your tenant settings, which defaults to **Restricted**.

    For more information on configuring tenant-level settings, see [Manage access to objects]().
* **Define Scope-Based Access Control (SBAC)**: While per-object access controls the visibility of the report template itself, the underlying data in generated reports remains governed by SBAC. The scope of a generated report is based on the scope of the user who last saved the report template. Ensure the report template creator or last editor has the appropriate data permissions to provide intended results for all report recipients. For more information on defining SBAC, see [Manage user scope](../user-management/manage-user-scope).
{% endhint %}

<details>

<summary>Understanding report behavior</summary>

Because report templates are used to generate static report instances, it is important to understand how access is applied:

* **Generated reports is the same as report template access**: A user can access specific report instances generated from a report template to which they have at least **Viewer** access. Access to report instances is the same as the access to the report template used to generate them; if a user is granted access to a report template, they gain access also to all reports previously generated from it. Conversely, if access to the report template is removed, the user immediately loses access to those reports.
* **Data scoping**: Data in reports is generated based on the scope of the user who last saved the template. If an Owner leaves the organization, an Administrator must Change Owner to ensure reports continue to generate data correctly based on an active user's scope.
* **Inherited widget access**: Reports can include both **Public** and **Restricted** widgets. When a widget is added to a report template, the resulting generated report will display the data from that widget to all authorized report recipients, even if they cannot see that specific widget in their own Widget Library.

</details>

<details>

<summary>Change owner of a report template</summary>

To ensure continuity when personnel changes occur or to hand off management of a resource, administrators can change the ownership of custom report template objects.

{% hint style="info" %}
### Note

Only Account Admins and Instance Administrators have the authority to change the owner of an object.
{% endhint %}

When changing ownership, keep the following in mind:

* **Principals**: Ownership can only be transferred to an individual **User**. You cannot assign a User Group or an API Key as the Owner of a report template.
* **Schedules**: When ownership is transferred, any existing report schedules associated with the report template are automatically removed. The administrator performing the transfer will see a confirmation message, and the new Owner will receive a notification in the Notification Center. The new Owner must manually redefine the schedule to resume automated report generation.

1. Select **Dashboards & Reports** → **Report Templates**.
2. Right-click the custom report template in the table and select **Change owner**.
3. Select the new owner from the list of users, and click **Change**.

</details>

<details>

<summary>How to configure access to report templates</summary>

**Step 1: Set role-level permissions**

Role permissions define the functional capabilities for report templates and determine what actions a user can take.

1. Select **Settings** → **Configurations** → **Access Management** → **Roles**.
2. Right-click the relevant user role, and select **Edit Role**.
3. Under **Components**, expand **Dashboards & Reports**, and locate **Reports**.
4. Configure access state:
   * **Disabled**: Users cannot navigate to the **Report Templates** or **Reports** pages. Report templates cannot be shared with this role.
   * **Enabled**: Allows report templates to be accessed and managed according to defined sub-permissions.
5. If **Enabled**, assign specific capabilities:
   * **Create Reports**: Enables the **New Template** button, allowing the user to create new custom report templates. The user who creates the report template is designated as the **Owner**. By default, newly created report templates are assigned an initial access state (**Restricted** or **Public**) based on your tenant-level access settings.
   * **Edit Public Reports**: Allows the user to modify custom report templates set to **Public**, even if they are not the **Owner**.
6. Click **Save**.

**Step 2: Manage sharing for a report template**

Once a custom report template exists, the Owner (or an authorized Editor) defines its visibility.

1. Select **Dashboards & Reports** → **Report Templates**.
2. Locate the custom report template you want to share in the table.
3. Right-click the custom report template and select the available access option. The menu option you see depends on your tenant-level settings:
   * **Share**: Use this if your admin enabled sharing. It allows you to grant access to specific users/groups and change the **General access** (**Public**/**Restricted**).
   * **Manage Access**: Use this if sharing is disabled. It is a restricted view that only allows you to toggle the **General access** between **Public** and **Restricted**. You cannot grant access to specific individuals.
4. (If sharing is enabled) Search for the **User**, **User Group**, or **API Key** and assign the access level: **Viewer** (read-only) or **Editor** (can modify and share).
5. Set the **General access** state:
   * **Restricted** (default): Private to the Owner and specifically invited principals.
   * **Public**: Visible to all users who have the **Reports** component enabled in their role.
6. Click **Save**.

</details>

<details>

<summary>Sharing icons for report templates</summary>

The following icons help you identify the security access of report templates in the table on the **Report Templates** page:

* ![unshared-query-icon.png](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-6359b4205fea8606544d7b4c7c5687156ace7e55%2Ffd83685b70685e9a5e735c9c2bde9702593ece6d1be3fa9da81dac6c398b7717.png?alt=media\&token=65511994-f056-4c06-b3b8-5fa5872d17e3): A **Restricted** report template you created that is not shared with anyone else.
* ![query-created-by-me-shared-icon.png](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-4c2484efc33cdb3c32f1c42d33c301ce206a1e9e%2Ff2e52fe278d89e3a187fae22b7c5a645a35ecbac5a4e84baa785a759609e40ed.png?alt=media\&token=7e80dc66-afe2-48fb-a324-73758b251878): A report template you created that is currently shared with other users, user groups, or API keys.
* ![query-created-by-someone-else-shared.png](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-211db7c1c72ee56b7a8668d8d4bfcc9d4cad3075%2Fc68972d774408ebfd8f5b417ddf5fa546708840fd5bd35a68436aea30b7c6f21.png?alt=media\&token=23201837-67a9-4f69-b295-16d40785f372): A report template created by another user that has been shared with you.
* ![PANW\_Query.png](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-ab9cbf4664bc7ca78d8ad14b6930c1971098f501%2F166b1287c043c7d155758b65cc6295d55aab36df8c01e9f42ae5ea8f06bce5ab.png?alt=media\&token=b03e98c1-01c3-4136-a433-1efc1128aa1f): A standard system report template provided by Palo Alto Networks. These are always **Public**, read-only, and cannot be deleted or edited, and their ownership cannot be transferred. Yet, you can **Duplicate** a system report template to create a custom version that you can then modify and share.

</details>

<details>

<summary>Import and export report templates</summary>

You can move report templates between different Cortex AgentiX tenants using the import and export functionality. Access and ownership are handled as follows during this process:

* **Export**: To export a report template, you must have at least **Viewer** access to that report template. The exported file contains the configuration of the report template but does not include the original access list or ownership data.
* **Import**: When you import a report template into a tenant:
  * **New report template**: If the report template does not already exist in the tenant, you are automatically designated as the **Owner**.
    * **Default access**: The report template is created with **Restricted** General access by default, regardless of its setting in the original tenant.
  * **Existing report template**: If the report template already exists in the system, the imported template will be updated (overwriting the template definition), but the current **Owner** and access configuration remain unchanged.

</details>
