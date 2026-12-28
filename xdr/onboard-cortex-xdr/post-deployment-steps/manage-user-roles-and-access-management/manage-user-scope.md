---
description: >-
  Configure Scope-Based Access Control (SBAC) to limit access to Cortex XDR data
  and content.
tags:
  - cortex-xdr
---

# Manage user scope

{% hint style="warning" %}
### Prerequisite

* Configuring user scopes in Cortex XDR Access Management requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default. For more information, see _Predefined user roles_ in [Set up users and roles](../../deployment-steps/set-up-users-and-roles).
* By default, **Enable Scope Based Access Control** is disabled in Settings → Configurations → General → **Server Settings**, and granular scoping is not enforced. Before enabling SBAC, we recommend that you first ensure that the users, user groups, and API Keys defined in Cortex XDR are granted the required access by assigning the relevant scopes.
{% endhint %}

Review the following topics:

* [Set up users and roles](../../deployment-steps/set-up-users-and-roles)
* [User group management](../../deployment-steps/set-up-users-and-roles/user-group-management)
* [Assign user roles and groups](../../deployment-steps/set-up-users-and-roles/assign-user-roles-and-groups)
* [Manage user roles and access management]()

<details>

<summary>What is SBAC?</summary>

Cortex XDR enables you to use Scope-Based Access Control (SBAC) in combination with Role-Based Access Control (RBAC) to define precise access controls according to your organization's security policies. While RBAC defines what a role can access and the actions that can be performed, SBAC determines the specific data and content displayed when accessing these areas and performing those actions.

Users with **Access Management** permission apply scopes to limit the data and content that users can be granted access to in Cortex XDR, which are divided into different scoping areas. The scoping areas include Assets, Cases and Issues, and Endpoints, which can be applied as relevant to the enforcement area or entity. For example, an Investigator role might have access to asset information based on the RBAC permissions, but the SBAC granular scoping configuration could limit that investigator's view and control to only assets within a particular scoping area. This hybrid approach ensures scalability and granular control, significantly strengthening system security by ensuring only authorized users are granted access to the relevant data that the user requires for their designated role.

Granular scoping for all scoping areas is configured in users, user groups, or API Keys according to the designated user role. Users are granted granular scoping access based on the user role assigned to them either in a user group or directly.

</details>

<details>

<summary>Things to consider before configuring SBAC</summary>

Before you begin setting Scope-Based Access Control (SBAC) granular scoping, consider the following information:

* SBAC is disabled by default, which means that users have access to all content and data in the areas they have access to according to the RBAC permissions defined in their role.
* To best address Cases that span across all scopes, we recommend that there always be designated users with full access to all cases, issues, assets, and findings.
* Some areas and features in Cortex XDR do not comply with SBAC. In these cases, use RBAC permissions to restrict access. For more information, see [Functional areas that respect and don't respect SBAC](#functional-areas-that-respect-and-dont-respect-sbac).
* Respecting SBAC has some performance overhead when opening the Cases, Issues, Findings, and Assets tables, which can take more time.
* In Reports, SBAC applies when a report is manually generated. Scheduled reports run in the scope of the user who created or last updated the report template. Be aware that once a report is generated, it can be shared with others; exercise caution when distributing reports, as recipients might not be authorized to view the data they contain.
* For users who upgraded from a previous version of Cortex XDR to the current version, see the [What's New in Cortex XDR 5.x Guide](https://app.gitbook.com/s/CLlcXfXjtSjJlneqhjgm/) for specific changes that you should know about.

</details>

<details>

<summary>Understand scoping</summary>

**Scoping areas**

User Groups, Users, and API Keys can be scoped according to the following scoping areas:

*   **Assets**: Provides access to the assets associated with asset groups, and enables you to access their related cases, issues, and findings. When using asset groups, you can limit access based only on this list of attributes: Name, Class, Category, Provider, Region, Organization Id, Organization Name, Account Name, Realm, Business Application Names, Kubernetes Resource Cluster, Kubernetes Resource Namespace, Repository Name, Resource Group, Tags, and Hierarchy Path.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Use the existing Realm attribute whenever you need to scope based on the Account ID.</p></div>

    * When you create or edit an Asset Group, the changes are applied immediately to new assets and to existing assets that have been updated. Yet, it can take a few hours for the changes to appear on existing assets that have not been updated. For more information, see [Asset groups](../../../detect-investigate-and-respond-to-threats/asset-management/asset-groups).
* **Cases and Issues**: Provides access to domains to view their related cases and issues.
* **Endpoints**: Applies scoping on an endpoint as an entity and provides access to **Endpoint Groups** and **Endpoint Tags** to view their related agent management and enterprise policies.

{% hint style="info" %}
### Note

This configuration can impact the visibility of the related **Security** domain in the **Cases and Issues** scope area, but with not affect asset visibility.
{% endhint %}

{% hint style="info" %}
**Note**

Access to the `asset_groups` dataset is managed through **Dataset Access Management** permissions within the user role.
{% endhint %}

**Scoping Behaviors**

* Access to cases and issues is determined by a combination of Assets, Endpoints, and Domains. Access is granted if the domain is in scope and either an associated asset OR endpoint agent is in scope. Below is a visual representation of the access logic.\
  <img src="https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-327c495f3aaa4fbc3771c353b83237b1738a1666%2Fimage%20(43).png?alt=media" alt="" data-size="original">
* If only a subset of affected assets, endpoints, or issue domains are within a user's scope, the user can still view the full list of all items within a Case they have access to. While items outside of their scope remain visible in the list, the user cannot access further details or open the specific cards for those out-of-scope assets, endpoints, or issues.
* Cases and Issues of deleted assets do not have affected assets and so are not affected by asset-led SBAC or Endpoints.
* The behavior of cases and issues with affected endpoints depends on the **Endpoint Scoping mode**.
* XQL queries that use the `cases` and `issues` datasets respect both **Assets** and **Cases and Issues** scoping configurations.

</details>

<details>

<summary>Functional areas that respect and don't respect SBAC</summary>

It is important to review both the functional areas and features in Cortex XDR that are respected and not fully respected so you can decide what actions to take in your tenant.

**Functional areas respected**

Scope-Based Access Control (SBAC) applies to the following functional areas in Cortex XDR:

{% hint style="info" %}
### Important

Some areas and features in Cortex XDR do not respect SBAC. In these cases, use RBAC permissions to restrict access.
{% endhint %}

| Functional Areas                           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Related Scoping Area                                                                                                   |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Cases, Issues, Findings, and Assets tables | View and manage cases, issues, findings, and assets, and take actions in these tables.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | <ul><li><strong>Assets</strong></li><li><strong>Cases and Issues</strong></li><li><strong>Endpoints</strong></li></ul> |
| Dashboard and Reports                      | <p>Scoping takes place only on the following:</p><ul><li>XQL-related widgets based on XQL queries that use the <code>cases</code>, <code>issues</code>, <code>findings</code>, and <code>asset_inventory</code> datasets, and respect only the <strong>Assets</strong> scoping area configurations.</li><li>Agent-related widgets.</li></ul><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>XQL-based dashboard widgets may require a few hours to initially reflect changes to the list or definitions of asset groups used for scoping. To view the most current data immediately, refresh the dashboard or its XQL widgets.</p></div> | <ul><li><strong>Assets</strong></li><li><strong>Cases and Issues</strong></li><li><strong>Endpoints</strong></li></ul> |
| Public APIs                                | Public APIs that access Cases, Issues, Findings, and Assets information respect Scope-Based Access Control (SBAC).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | <ul><li><p><strong>Assets</strong></p><ul><li><strong>Cases and Issues</strong></li></ul></li></ul>                    |
| Cortex Query Language (XQL)                | <p>When using XQL with <code>cases</code>, <code>issues</code>, <code>findings</code>, and <code>asset_inventory</code> datasets, keep in the mind the following:</p><ul><li>XQL respects asset-led SBAC and the <strong>Cases and Issues</strong> scoping configuration.</li><li>These scoping controls are enforced across all XQL-based features, including XQL queries and dashboard widgets.</li></ul><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>XQL queries for cases and issues do not respect the <strong>Endpoints</strong> scoping area configurations.</p></div>                                                         | **Assets**                                                                                                             |
| Endpoint Administration table              | View endpoints and take actions on endpoints.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | **Endpoints**                                                                                                          |
| Policy Management                          | Create and edit Prevention policies and profiles, Extension policies and profiles, and global and device Exceptions that are within the scope of the user.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | **Endpoints**                                                                                                          |
| Action Center                              | View and take actions only on endpoints that are within the scope of the user.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | **Endpoints**                                                                                                          |
| Graph Search                               | Safely explore your environment in Graph Search with precise permission management. Assign users to User Groups and Asset Groups, ensuring they only see authorized graph nodes and relationships.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | **Assets**                                                                                                             |

**SBAC not fully respected functional areas**

Review these limitations before configuring access:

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
* Asset Group visibility in filters: Similar to domains, all Asset Groups are available for selection in filters across Cortex XDR, regardless of which specific Asset Groups are used for scoping a user. While SBAC limits the data (assets) a user can view, it does not restrict the visibility of the names of the Asset Groups themselves in filter drop-down menus.

</details>

<details>

<summary>How to configure granular scoping</summary>

Granular scoping is configured in users, user groups, or API keys, and applied to the user roles assigned. Users are then granted granular scoping access according to the user roles assigned to them in a user group or directly. The instructions below explain how to configure granular scoping according to Palo Alto Networks best practices.

Granular scoping is disabled and not enforced in Cortex XDR by default. Before enabling SBAC, we recommend that an administrator or a user with **Access Management** permissions first ensure that the users, user groups, and API Keys defined in Cortex XDR are granted the required access by assigning the relevant scopes. This user can then assign a scoping area to a Cortex XDR user (non-administrator), so the non-administrator user can manage only the specific scoping areas that are predefined within that scope.

Any changes made to the granular scoping of a user, user group, or API key are recorded on the **Management Audit Logs** page (**Settings** → **Management Audit Logs**). These events are categorized with the **Type** set to **Permissions** and the **Subtype** set to **Scope Edit**.

{% hint style="info" %}
### Note

Make sure to assign the required default granular scoping for users. This depends on the structure and divisions within your organization and the particular purpose of each organizational unit to which scoped users belong.
{% endhint %}

1. Ensure that you have the necessary administrator-level permissions.
2. Verify that the users, user groups, and API keys defined in Cortex XDR are assigned the relevant scopes.
   * To verify the granular scoping of a user, select **Settings** → **Configurations** → **Access Management** → **Users**, right-click the user name, and select **Edit User Permissions**.
   * To verify the granular scoping of a user group, select **Settings** → **Configurations** → **Access Management** → **User Groups**, right-click the user group, and select **Edit Group**.
   * To verify the granular scoping of an API key, select **Settings** → **Configurations** → **Integrations** → **API Keys**, right-click the API key, and select **Edit**.
3.  In the **Scope** tab, expand the scoping areas to review the current granular scoping definitions by clicking the chevron icon (**>**) beside the scoping area title, and make any changes required. The following table explains the options available to configure:

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Important</h3><p>Before configuring, ensure that you review the <a href="#understand-scoping">Understand scoping</a> section.</p></div>

    **Assets**

    Set the **Scope** by selecting one of the following:

    * **No assets**: No asset is accessible.
    * **All assets**: Defines access to all assets.
    * **Select asset groups**: Defines access to the specific assets associated with the Asset Groups selected, and to view all their related cases, issues, and findings for these specific assets and Asset Groups. Under **Select asset groups**, define the specific asset groups that you want to grant access. Only Asset Groups relevant for scoping are listed, which are asset groups that are using only the asset attributes listed in Manage user scope (under **Understand scoping** → **Scoping Areas** → **Assets**).

    The scoping of assets also affects the scoping of cases, issues, and findings. Visibility of a case or issue is determined by the presence of associated entities:

    * If a case or issue is associated with only an asset OR only an endpoint agent, it is visible only if that specific entity is within the user's scope and the domain is in scope.
    * If a case or issue is associated with both an asset AND an endpoint agent, it is visible if either the asset OR the endpoint agent is within the user's scope and the domain is in scope.
    * If a case or issue has no associated asset or endpoint agent, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>Visibility of Security domain Issues that refer to assets with agents is controlled by the <strong>Endpoints</strong> scoping configuration.</p></div>

    **Cases and Issues**

    Set the **Scope** by selecting one of the following:

    * **No cases and issues**: Defines access to no cases and issues. In this scope, the user will not see any case or issue.
    * **All cases and issues**: Defines access to all cases and issues. Users can view cases or issues where either the referenced asset OR endpoint agent is in scope. Use the **Assets** and **Endpoints** sections to define which entities are in scope.
    *   **Select domains**: Defines access to the domains selected to view their related cases and issues. Under **Select domains**, define the specific domains that you want to grant access.

        Users can only view cases or issues that belong to a domain for which the user has a scope, and where either the referenced asset or endpoint agent is within their scope. Use the **Assets**, **Endpoints**, and **Cases and Issues** (Select domains) sections to define which entities and domains are in scope.

    When selecting **All cases and issues** or **Select domains**, you can separately configure access to issues and cases that lack an asset reference or where the referenced asset is not in **All Assets** and **All Endpoints** inventories. To provide access, select the **Allow access to cases and issues that are not referencing known assets or endpoints** checkbox. Once selected, you can specifically control which users have access to issues and cases that lack **Affected Assets** (as seen in the issue’s panel) and **Assets** (as seen in the case's panel), or where the listed assets are not part of the Asset or Endpoint inventories. When the assets listed are not part of the inventories, the asset string is typically non-clickable. In some cases, such as for identity-related issues, assets may open a dedicated **User Risk View**, which differs from the standard inventories panels. In the **Issues** and **Cases** tables, such items can be identified by empty values in the following columns: Asset IDs, Target Agent Identifier, and Source Agent Identifier.

    **Endpoints**

    Set the **Scope** by selecting one of the following:

    *   **No endpoints**: Defines access to no endpoints with no ability to view their related agent management and enterprise policies.\
        Visibility of a case or issue is determined by the presence of associated entities:

        * If a case or issue is associated with only an endpoint agent OR only an asset, it is visible only if that specific entity is within the user's scope and the domain is in scope.
        * If a case or issue is associated with both an endpoint agent AND an asset, it is visible if either the endpoint agent OR the asset is within the user's scope and the domain is in scope.
        * If a case or issue has no associated endpoint agent or asset, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting.

        For more information, see the SBAC access logic diagram in _Scoping behaviors_ under [Understand scoping](#understand-scoping).
    * **All endpoints**: Defines access to all endpoints with the ability to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.
    * **Select specific (at least one required)**: Defines specific access to all endpoint groups by selecting **Endpoint Groups** or all endpoint tags by selecting **Endpoint Tags** to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.
4. Click **Save**.
5. Repeat steps 2–4 for all users, user groups, and API keys.
6. Enable granular scoping in Cortex XDR.
   1. Select **Settings** → **Configurations** → **General** → **Server Settings**, and select **Enable Scope Based Access Control**.
   2. Optionally select the **Endpoint Scoping Mode**:
      * **Permissive**: Users with at least one scope tag can access an entity with that tag.
      * **Restrictive**: Users must have every scope tag assigned to the entity.
   3. Click **Save**.

Afterwards, users can access Cortex XDR only within their assigned granular scopes.

</details>
