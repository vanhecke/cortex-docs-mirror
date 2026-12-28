---
description: Manage user scope to control access to Cortex Data Security data.
tags:
  - cortex-data-security
---

# Manage user scope

{% hint style="warning" %}
### Prerequisite

* Configuring user scopes in Cortex Data Security Access Management requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default. For more information, see [Predefined user roles](../../../deployment-checklist/set-up-users-and-roles#predefined-user-roles).
* By default, **Enable Scope Based Access Control** is disabled in Settings → Configurations → General → **Server Settings**, and granular scoping is not enforced. Before enabling SBAC, we recommend that you first ensure that the users, user groups, and API Keys defined in Cortex Data Security are granted the required access by assigning the relevant scopes.
{% endhint %}

Review the following topics:

* [Set up users, groups, and roles](../../deployment-checklist/set-up-users-and-roles)
* [User group management](../../deployment-checklist/set-up-users-and-roles/user-group-management)
* [Assign user roles and groups](../../deployment-checklist/set-up-users-and-roles/assign-user-roles-and-groups)
* [Manage user roles and access management]()

<details>

<summary>What is SBAC?</summary>

Cortex Data Security enables you to use Scope-Based Access Control (SBAC) in combination with Role-Based Access Control (RBAC) to define precise access controls according to your organization's security policies. While RBAC defines what a role can access and the actions that can be performed, SBAC determines the specific data and content displayed when accessing these areas and performing those actions.

Users with **Access Management** permission apply scopes to limit the data and content that users can be granted access to in Cortex Data Security, which are divided into different scoping areas. The scoping areas include Assets, Cases and Issues, and Endpoints, which can be applied as relevant to the enforcement area, entity, or dataset. For example, an Investigator role might have access to asset information based on the RBAC permissions, but the SBAC granular scoping configuration could limit that investigator's view and control to only assets within a particular scoping area. This hybrid approach ensures scalability and granular control, significantly strengthening system security by ensuring only authorized users are granted access to the relevant data that the user requires for their designated role.

Granular scoping for all scoping areas is configured in users, user groups, or API Keys according to the designated user role. Users are granted granular scoping access based on the user role assigned to them either in a user group or directly.

</details>

<details>

<summary>Things to consider before configuring SBAC</summary>

Before you begin setting Scope-Based Access Control (SBAC) granular scoping, consider the following information:

* SBAC is disabled by default, which means that users have access to all content and data in the areas they have access to according to the RBAC permissions defined in their role.
* To best address Cases that span across all scopes, we recommend that there always be designated users with full access to all cases, issues, assets, and findings.
* Some areas and features in Cortex Data Security do not comply with SBAC. In these cases, use RBAC permissions to restrict access. For more information, see [Functional areas that respect and don't respect SBAC](#functional-areas-that-respect-and-dont-respect-sbac).
* Respecting SBAC has some performance overhead in the following areas:
  * When opening the Cases, Issues, Findings, and Assets tables, which can take more time.
  * When defining a filter for access row-level scoping on raw datasets, the more complex the filter is, the greater the performance overhead. For optimal performance, we recommend using a single field in the scope definition and simple comparison operators.
* In Reports, SBAC applies when a report is manually generated. Scheduled reports run in the scope of the user who created or last updated the report template. Be aware that once a report is generated, it can be shared with others; exercise caution when distributing reports, as recipients might not be authorized to view the data they contain.

</details>

<details>

<summary>Understand scoping</summary>

**Scoping areas**

User Groups, Users, and API Keys can be scoped according to the following scoping areas:

*   **Assets**: Provides access to the assets associated with asset groups, and enables you to access their related cases, issues, and findings. When using asset groups, you can limit access based only on this list of attributes: Name, Class, Category, Provider, Region, Organization Id, Organization Name, Account Name, Realm, Business Application Names, Kubernetes Resource Cluster, Kubernetes Resource Namespace, Repository Name, Resource Group, Tags, and Hierarchy Path.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Use the existing Realm attribute whenever you need to scope based on the Account ID.</p></div>

    * When you create or edit an Asset Group, the changes are applied immediately to new assets and to existing assets that have been updated. Yet, it can take a few hours for the changes to appear on existing assets that have not been updated. For more information, see Asset groups.
* **Cases and Issues**: Provides access to domains to view their related cases and issues.
*   **Endpoints**: Applies scoping on an endpoint as an entity and provides access to **Endpoint Groups** and **Endpoint Tags** to view their related agent management and enterprise policies.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>This configuration can impact the visibility of the related <strong>Security</strong> domain in the <strong>Cases and Issues</strong> scope area, but with not affect asset visibility.</p></div>

{% hint style="info" %}
**Note**

Access to the `asset_groups` dataset is managed through **Dataset Access Management** permissions within the user role.
{% endhint %}

**Scoping Behaviors**

* When applicable, all conditions must be met to apply the scope configuration. For example, an issue with an affected asset is accessible only if the asset is in scope and the issue's domain is in scope. Similarly, a Case with multiple issues, where some have affected assets and others have affected endpoints, will be inaccessible if the Endpoint condition is set to 'No Endpoints,' even if the affected assets satisfy the Assets condition.
* If only a subset of affected assets, endpoints, or issue domains are within a user's scope, the user can still view the full list of all items within a Case they have access to. While items outside of their scope remain visible in the list, the user cannot access further details or open the specific cards for those out-of-scope assets, endpoints, or issues.
* Cases and Issues of deleted assets do not have affected assets and so are not affected by asset-led SBAC or Endpoints.
* The behavior of cases and issues with affected endpoints depends on the **Endpoint Scoping mode**.
* XQL queries that use the `cases` and `issues` datasets respect both **Assets** and **Cases and Issues** scoping configurations.

</details>

<details>

<summary>Functional areas that respect and don't respect SBAC</summary>

It is important to review both the functional areas and features in Cortex Data Security that are respected and not fully respected so you can decide what actions to take in your tenant.

**Functional areas respected**

Scope-Based Access Control (SBAC) applies to the following functional areas in Cortex Data Security:

{% hint style="info" %}
### Important

Some areas and features in Cortex Data Security do not respect SBAC. In these cases, use RBAC permissions to restrict access.
{% endhint %}

| Functional Area                            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Related scoping area                                                                                                   |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Cases, Issues, Findings, and Assets tables | View and manage cases, issues, findings, and assets, and take actions in these tables.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | <ul><li><strong>Assets</strong></li><li><strong>Cases and Issues</strong></li><li><strong>Endpoints</strong></li></ul> |
| Dashboard and Reports                      | <p>Scoping takes place only on the following:</p><ul><li>XQL-related widgets based on XQL queries that use the <code>cases</code>, <code>issues</code>, <code>findings</code>, and <code>asset_inventory</code> datasets, and respect only the <strong>Assets</strong> scoping area configurations.</li><li>Agent-related widgets.</li></ul><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>XQL-based dashboard widgets may require a few hours to initially reflect changes to the list or definitions of asset groups used for scoping. To view the most current data immediately, refresh the dashboard or its XQL widgets.</p></div> | <ul><li><strong>Assets</strong></li><li><strong>Cases and Issues</strong></li><li><strong>Endpoints</strong></li></ul> |
| Public APIs                                | Public APIs that access Cases, Issues, Findings, and Assets information respect Scope-Based Access Control (SBAC).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | <ul><li><strong>Assets</strong></li><li><strong>Cases and Issues</strong></li></ul>                                    |
| Cortex Query Language (XQL)                | <p>When using XQL with <code>cases</code>, <code>issues</code>, <code>findings</code>, and <code>asset_inventory</code> datasets, keep in the mind the following:</p><ul><li>XQL respects asset-led SBAC and the <strong>Cases and Issues</strong> scoping configuration.</li><li>These scoping controls are enforced across all XQL-based features, including XQL queries and dashboard widgets.</li><li><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>XQL queries for cases and issues do not respect the <strong>Endpoints</strong> scoping area configurations.</p></div></li></ul>                                                | **Assets**                                                                                                             |
| Endpoint Administration table              | View endpoints and take actions on endpoints.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | **Endpoints**                                                                                                          |
| Policy Management                          | Create and edit Prevention policies and profiles, Extension policies and profiles, and global and device Exceptions that are within the scope of the user.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | **Endpoints**                                                                                                          |
| Action Center                              | View and take actions only on endpoints that are within the scope of the user.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | **Endpoints**                                                                                                          |
| Identity Security                          | View and manage identity assets, permissions, and issues that are within the scope of the user. For more information, see Manage RBAC and SBAC in Cortex Cloud Identity Security.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | <ul><li><strong>Assets</strong></li><li><strong>Cases and Issues</strong></li></ul>                                    |
| Cloud Workload Policies                    | View Data Security Workload Policies when user access is scoped to any of the available options: **All assets**, **No assets**, or **Select asset groups**. When no SBAC restriction is applied, the user’s access is determined solely by their RBAC permissions. For more information, see Cloud Workload Policies and Rules.                                                                                                                                                                                                                                                                                                                                                                            | **Assets**                                                                                                             |
| Graph Search                               | Safely explore your environment in Graph Search with precise permission management. Assign users to User Groups and Asset Groups, ensuring they only see authorized graph nodes and relationships.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | **Assets**                                                                                                             |
| Compliance                                 | Access to compliance assessment results, assessment profiles, and reports is governed by SBAC based on the configured **Assets** scope. Furthermore, users can only view data within the Compliance Overview Dashboard for their assigned asset groups.                                                                                                                                                                                                                                                                                                                                                                                                                                                    | **Assets**                                                                                                             |

**SBAC not fully respected functional areas**

Ensure that you review the points below that explain the main functional areas with limitations with respecting SBAC, so you can decide how to handle this in your tenant.

A suggested action is provided when applicable.

* Access to datasets:
  * Access to the `alerts` and `incidents` datasets do not support SBAC. As a result, consider limiting users from accessing these datasets by excluding access to the datasets mentioned above using Dataset Views, and only enabling access to `cases` and `issues` datasets that respect SBAC.
  * Access to the endpoints dataset via XQL does not respect endpoint-led SBAC. In this case, use RBAC permissions to restrict access to the endpoints dataset and permit access only to users who can see information for all agents.
* Automation Rules: Automation rules are executed using the full system scope. Users authorized to edit or run automation rules can configure the system to run scripts or playbooks that can interact with data across the entire system. It is recommended to allow users with full access to all assets to create and edit automation rules.
* Command Centers: Aggregate numbers in Command Centers can also sum up data that is not in the user scope. When pivoting from Command Centers to the Cases, Issues, Findings, and Assets tables, these tables do respect SBAC. We recommend limiting the users who access Command Centers, and these users should be granted a broader scope. For all other users, disable access in RBAC settings (Dashboards & Reports → Command Center Dashboards).
*   Host Inventory

    We recommend disabling access in RBAC settings (Investigation & Response → Search → Host Insights).
*   Timeline widget

    As a workaround, you can disable access through RBAC permissions by disabling Dashboards (Dashboards & Reports → Dashboards).
* Notification Center
* Agent Installation widget: This widget is not available for scoped users.
* Drop-downs of cases and issues domains: Drop-downs of these domains display all domains.
* Asset Group visibility in filters: Similar to domains, all Asset Groups are available for selection in filters across Cortex Data Security, regardless of which specific Asset Groups are used for scoping a user. While SBAC limits the data (assets) a user can view, it does not restrict the visibility of the names of the Asset Groups themselves in filter drop-down menus.
* KSPM dashboard: Users can access all information on the dashboard when their user access is scoped to view All assets or assigned to the Instance Administrator role. Otherwise, users with granular scoping set to No assets or Select asset groups will have limited access to the dashboard. For more information on the KSPM dashboard, see KSPM dashboard.
* Cloud Workload Policies: Users with SBAC granular scoping (in addition to the RBAC permissions required for Cloud Workload Policies) can only view Cloud Workload Policies when their access is scoped to any of the available options: All assets, No assets, or Select asset groups. When no SBAC restriction is applied, the user’s access is determined solely by their RBAC permissions. As a result, if you want users to be able to edit and modify Cloud Workload Policies, use the RBAC permissions. For more information on Cloud Workload Policies, see Cloud Workload Policies and Rules.

</details>

<details>

<summary>How to configure granular scoping</summary>

Granular scoping is configured in users, user groups, or API keys, and applied to the user roles assigned. Users are then granted granular scoping access according to the user roles assigned to them in a user group or directly. The instructions below explain how to configure granular scoping according to Palo Alto Networks best practices.

Granular scoping is disabled and not enforced in Cortex Data Security by default. Before enabling SBAC, we recommend that an administrator or a user with **Access Management** permissions first ensure that the users, user groups, and API Keys defined in Cortex Data Security are granted the required access by assigning the relevant scopes. This user can then assign a scoping area to a Cortex Data Security user (non-administrator), so the non-administrator user can manage only the specific scoping areas that are predefined within that scope.

Any changes made to the granular scoping of a user, user group, or API key are recorded on the **Management Audit Logs** page (**Settings** → **Management Audit Logs**). These events are categorized with the **Type** set to **Permissions** and the **Subtype** set to **Scope Edit**.

{% hint style="info" %}
### Note

Make sure to assign the required default granular scoping for users. This depends on the structure and divisions within your organization and the particular purpose of each organizational unit to which scoped users belong.
{% endhint %}

1. Ensure that you have the necessary administrator-level permissions.
2. Verify that the users, user groups, and API keys defined in Cortex Data Security are assigned the relevant scopes.
   * To verify the granular scoping of a user, select **Settings** → **Configurations** → **Access Management** → **Users**, right-click the user name, and select **Edit User Permissions**.
   * To verify the granular scoping of a user group, select **Settings** → **Configurations** → **Access Management** → **User Groups**, right-click the user group, and select **Edit Group**.
   * To verify the granular scoping of an API key, select **Settings** → **Configurations** → **Integrations** → **API Keys**, right-click the API key, and select **Edit**.
3.  In the **Scope** tab, expand the scoping areas to review the current granular scoping definitions by clicking the chevron icon (**>**) beside the scoping area title, and make any changes required. The following table explains the options available to configure:

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Important</h3><p>Before configuring, ensure that you review the <a href="#understand-scoping">Understand scoping</a> section.</p></div>

    <table><thead><tr><th width="206">Scoping Area</th><th>Granular Scoping Configurations</th></tr></thead><tbody><tr><td>Assets</td><td><p>Set the <strong>Scope</strong> by selecting one of the following:</p><ul><li><strong>No assets</strong>: No asset is accessible.</li><li><strong>All assets</strong>: Defines access to all assets.</li><li><strong>Select asset groups</strong>: Defines access to the specific assets associated with the Asset Groups selected, and to view all their related cases, issues, and findings for these specific assets and Asset Groups. Under <strong>Select asset groups</strong>, define the specific asset groups that you want to grant access. Only Asset Groups relevant for scoping are listed, which are asset groups that are using only the asset attributes listed in Manage user scope (under <strong>Understand scoping</strong> → <strong>Scoping Areas</strong> → <strong>Assets</strong>).</li></ul><p>The scoping of assets also affects the scoping of cases, issues, and findings.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>Visibility of Security domain Issues that refer to assets with agents is controlled by the <strong>Endpoints</strong> scoping configuration.</p></div></td></tr><tr><td>Cases and Issues</td><td><p>Set the <strong>Scope</strong> by selecting one of the following:</p><ul><li><strong>No cases and issues</strong>: Defines access to no cases and issues.</li><li><strong>All cases and issues</strong>: Defines access to all cases and issues. Users can view cases or issues referencing assets within their scope. Use the <strong>Assets</strong> section to define which assets are in scope.</li><li><p><strong>Select domains</strong>: Defines access to the domains selected to view their related cases and issues. Under <strong>Select domains</strong>, define the specific domains that you want to grant access.</p><p>Users can only view cases or issues referencing assets and endpoints within their scope. Use the <strong>Assets</strong> section to define which assets are in scope.</p></li></ul><p>When selecting <strong>All cases and issues</strong> or <strong>Select domains</strong>, you can separately configure access to issues and cases that lack an asset reference or where the referenced asset is not in <strong>All Assets</strong> and <strong>All Endpoints</strong> inventories. To provide access, select the <strong>Allow access to cases and issues that are not referencing known assets or endpoints</strong> checkbox. Once selected, you can specifically control which users have access to issues and cases that lack <strong>Affected Assets</strong> (as seen in the issue’s panel) and <strong>Assets</strong> (as seen in the case's panel), or where the listed assets are not part of the Asset or Endpoint inventories. When the assets listed are not part of the inventories, the asset string is typically non-clickable. In some cases, such as for identity-related issues, assets may open a dedicated <strong>User Risk View</strong>, which differs from the standard inventories panels. In the <strong>Issues</strong> and <strong>Cases</strong> tables, such items can be identified by empty values in the following columns: Asset IDs, Target Agent Identifier, and Source Agent Identifier.</p></td></tr><tr><td>Endpoints</td><td><p>Set the <strong>Scope</strong> by selecting one of the following:</p><ul><li><strong>No endpoints</strong>: Defines access to no endpoints with no ability to view their related agent management and enterprise policies.</li><li><strong>All endpoints</strong>: Defines access to all endpoints with the ability to view their related agent management and enterprise policies. This configuration can impact the visibility of related <strong>Security</strong> domain <strong>Cases and Issues</strong>, but will not affect asset visibility.</li><li><strong>Select specific (at least one required)</strong>: Defines specific access to all endpoint groups by selecting <strong>Endpoint Groups</strong> or all endpoint tags by selecting <strong>Endpoint Tags</strong> to view their related agent management and enterprise policies. This configuration can impact the visibility of related <strong>Security</strong> domain <strong>Cases and Issues</strong>, but will not affect asset visibility.</li></ul></td></tr></tbody></table>
4. Click **Save**.
5. Repeat **steps 2 to 4** until you have configured all users, user groups, and API keys with the correct granular scoping access.
6.  Enable granular scoping in Cortex Data Security.

    1. Select **Settings** → **Configurations** → **General** → **Server Settings**, and select the **Enable Scope Based Access Control** toggle.
    2. (Optional) You can select the **Endpoint Scoping Mode**, which is defined per tenant:
       * **Permissive:** Enables users with at least one scope tag to access the relevant entity with that same tag.
       * **Restrictive:** Users must have all the scoped tags that are tagged within the relevant entity of the system.
    3. Click **Save**.

    When you are finished, all the users in Cortex Data Security are now able to use Cortex Data Security only within the granular scoping granted according to their assigned user roles.

</details>
