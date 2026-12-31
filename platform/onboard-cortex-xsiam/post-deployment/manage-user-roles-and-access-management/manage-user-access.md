# Manage user access
> Manage Cortex user access with roles, user groups, RBAC permissions, SBAC scopes, and XQL dataset row controls.
Applies to: XSIAM CLOUD-PM CLOUD-RT DSPM
Topics: admin
src: cortex-xsiam/onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-access, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-access, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-access, data-security-documentation/onboard-and-configure/post-onboarding/manage-user-roles-and-access-management/manage-user-access

**Warning:**
### Prerequisite

[only XSIAM]

* Managing users, roles, scopes, user groups, authentication settings in Cortex XSIAM Access Management requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default. For more information, see _Predefined user roles_ in [Set up users and roles](../../deployment-steps/set-up-users-and-roles.md).
* To make users visible in the **Users** list within the Cortex tenant, an administrator must first assign them the **Cortex User** role on the **Edit User** screen in the **Manage User Console** of the Customer Support Portal (CSP). This role assignment in the CSP controls both the user's visibility in the tenant and their ability to authenticate via the CSP. For more information, see Cortex Gateway Administrator Guide.

[/only]

[only CLOUD-PM CLOUD-RT]

* Managing users, roles, scopes, user groups, authentication settings in Cortex Access Management requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default. For more information, see _Predefined user roles_ in [Set up users, groups, and roles](../../../onboard-and-configure/deployment-steps-and-checklist/set-up-users-and-roles.md).
* To make users visible in the **Users** list within the Cortex tenant, an administrator must first assign them the **Cortex User** role on the **Edit User** screen in the **Manage User Console** of the Customer Support Portal (CSP). This role assignment in the CSP controls both the user's visibility in the tenant and their ability to authenticate via the CSP. For more information, see Cortex Gateway Administrator Guide.

[/only]

[only DSPM]

* Managing users, roles, scopes, user groups, authentication settings in Cortex Data Security Access Management requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default. For more information, see Predefined user roles.
* To make users visible in the **Users** list within the Cortex tenant, an administrator must first assign them the **Cortex User** role on the **Edit User** screen in the **Manage User Console** of the Customer Support Portal (CSP). This role assignment in the CSP controls both the user's visibility in the tenant and their ability to authenticate via the CSP. For more information, see [Cortex Gateway Administrator Guide](../../../../reference/gateway/readme.md).

[/only]

### Role and permission management

While the CSP controls initial visibility and access, you must update the specific permissions associated with each role within the tenant itself or via the **Roles** tab in the **Cortex Gateway**.

The following applies to user access and retention:

* SSO-only access: To allow a user to appear in the tenant while restricting them to SSO login only, assign them the **Cortex User** role in the CSP, but do not assign them a direct role or a default role in the Cortex Gateway or the tenant.
* Access revocation: If no role is assigned to a user (either directly or through a user group) in the Cortex Gateway or the tenant, the user cannot access the tenant. The user is subsequently revoked in the Cortex Gateway, and their information is no longer saved.

### Manage users in the Cortex tenant

Once users are visible in the tenant, perform the following tasks in Cortex to edit permissions, import multiple users, view permissions, or manage user status.

[only XSIAM]

**Note:**
**Note**

SSO-provisioned users are subject to automatic removal policies based on system inactivity. Administrators can configure this removal threshold (30–180 days) under the [Security Settings](../configure-security-settings.md). Once the threshold is met, the account is permanently purged from the Users table. User removal events are recorded in the **Management Audit Logs** page.

[/only]

[only CLOUD-PM CLOUD-RT]

**Note:**
SSO-provisioned users are subject to automatic removal policies based on system inactivity. Administrators can configure this removal threshold (30–180 days) under the [Security Settings](../configure-security-settings.md). Once the threshold is met, the account is permanently purged from the Users table. User removal events are recorded in the **Management Audit Logs** page.

[/only]

[only DSPM]

**Note:**
SSO-provisioned users are subject to automatic removal policies based on system inactivity. Administrators can configure this removal threshold (30–180 days) under the Security Settings. Once the threshold is met, the account is permanently purged from the Users table. User removal events are recorded in the **Management Audit Logs** page.

[/only]

**Edit user permissions**

Update a user's role and scope, add a user to a user group, and view permissions based on the role, scope, and user groups assigned to the user.

[only XSIAM]

You can configure granular scoping for Scope-Based Access Control (SBAC) by granting access only to the relevant data that the user requires for their designated role. Administrators apply scopes to limit the data and content that users can be granted access to in Cortex XSIAM, which are divided into different scoping areas. The scoping areas include Assets, Cases and Issues, Endpoints, and Datasets Rows, which can be applied as relevant to the enforcement area, entity, or dataset. For more information, see [Manage user scope](manage-user-scope.md).

[/only]

[only CLOUD-PM CLOUD-RT]

You can configure granular scoping for Scope-Based Access Control (SBAC) by granting access only to the relevant data that the user requires for their designated role. Administrators apply scopes to limit the data and content that users can be granted access to in Cortex, which are divided into different scoping areas. The scoping areas include Assets, Cases and Issues, and Endpoints, which can be applied as relevant to the enforcement area, entity, or dataset. For more information, see [Manage user scope](../../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

[/only]

[only DSPM]

You can configure granular scoping for Scope-Based Access Control (SBAC) by granting access only to the relevant data that the user requires for their designated role. Administrators apply scopes to limit the data and content that users can be granted access to in Cortex Data Security, which are divided into different scoping areas. The scoping areas include Assets, Cases and Issues, and Endpoints, which can be applied as relevant to the enforcement area, entity, or dataset. For more information, see Manage user scope.

[/only]

**Note:**
* You can only reduce the permissions of an Account Admin user via Cortex Gateway.
* Non-administrator users with **Access Management** permissions are restricted from granting, modifying, or removing the **Instance Administrator** role for any user, user group, or API key. Additionally, the **Edit** and **Remove** buttons are hidden for users who already hold an effective **Instance Administrator** role.

1. Select **Settings** → **Configurations** → **Access Management** → **Users**.
2.  Right-click the relevant user, and select **Edit User Permissions**.

### Tip
To apply the same settings to multiple users, select them, and then right-click and select **Edit User Permissions**.

3. In the **Role** tab, under **Role**, select the default or custom role.
4. (Optional) Under **User Groups**, add the user to a group.
5.  (Optional) Under **Show Accumulated Permissions**:

    1. Do one of the following:
       * Select all to view the combined permissions for every role and user group assigned to the user.
       * Select a specific role assigned to the user to view the available permissions for that role.
    2. Under **Components**, expand each list to view the permissions to the various Cortex components.
    3. Under **Datasets**, there are two possibilities for viewing a user's dataset access permissions:
       * When dataset access management is enabled and the user has access to certain Cortex Query Language (XQL) datasets, the datasets are listed.
       * When dataset access management is disabled and users have access to all XQL datasets, the text **No dataset has been selected** is displayed.

### Note

[only XSIAM CLOUD-RT]

- User-managed datasets (User, Lookup, Dataset Views, and Correlation) are no longer listed here. They are managed via the Dataset Management page and per-object sharing.

[/only]

[only CLOUD-PM DSPM]

- User-managed datasets (User, Lookup, Dataset Views, and Correlation) are no longer listed here. These datasets are managed using the **Dataset Management** page and per-object sharing.

[/only]

- User permissions for components and datasets are based on the access permissions set in the user role. For more information on editing these user role permissions, see [Manage user roles](manage-user-roles.md).

6.  (Optional) You can configure granular scoping:

    1. Click the **Scope** tab.
    2.  Under **Scope Definition**, expand the scoping areas that you want to grant the user role access to in the tenant by clicking the chevron icon (**>**) beside the scoping area title, and make any changes required. The following table explains the options available to configure:

[only XSIAM CLOUD-PM]

### Important
Before configuring, ensure that you review **Understand scoping** in the [Manage user scope](manage-user-scope.md) section.

[/only]

[only XSIAM]

| Scoping Area | Granular Scoping Configurations |
|---|---|
| Assets | Set the **Scope** by selecting one of the following:

- **No assets**: No asset is accessible.

- **All assets**: Defines access to all assets.

- **Select asset groups**: Defines access to the specific assets associated with the Asset Groups selected, and to view all their related cases, issues, and findings for these specific assets and Asset Groups. Under **Select asset groups**, define the specific asset groups that you want to grant access. Only Asset Groups relevant for scoping are listed, which are asset groups that are using only the asset attributes listed in [Manage user scope](manage-user-scope.md) (under **Understand scoping** → **Scoping Areas** → **Assets**).

The scoping of assets also affects the scoping of cases, issues, and findings.
Visibility of a case or issue is determined by the presence of associated entities. If a case or issue is associated with only an asset OR only an endpoint agent, it is visible only if that specific entity is within the user's scope and the domain is in scope. If a case or issue is associated with both an asset AND an endpoint agent, it is visible if either the asset OR the endpoint agent is within the user's scope and the domain is in scope.If a case or issue has no associated asset or endpoint agent, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting.
**Note**
Visibility of Security domain Issues that refer to assets with agents is controlled by the **Endpoints** scoping configuration.
|
| Cases and Issues | Set the **Scope** by selecting one of the following:

[shared B0030]

- **All cases and issues**: Defines access to all cases and issues. Access is granted if the domain is in scope and either an associated asset OR endpoint agent is in scope. Use the **Assets** and **Endpoints** sections to define which entities are in scope.

- **Select domains**: Defines access to the domains selected to view their related cases and issues. Under **Select domains**, define the specific domains that you want to grant access.
Users can only view cases or issues that belong to a domain for which the user has a scope, and where either the referenced asset or endpoint agent is within their scope. Use the **Assets**, **Endpoints**, and **Cases and Issues** (Select domains) sections to define which entities and domains are in scope.

When selecting **All cases and issues** or **Select domains**, you can separately configure access to issues and cases that lack an asset reference or where the referenced asset is not in **All Assets** and **All Endpoints** inventories. To provide access, select the **Allow access to cases and issues that are not referencing known assets or endpoints** checkbox. Once selected, you can specifically control which users have access to issues and cases that lack **Affected Assets** (as seen in the issue’s panel) and **Assets** (as seen in the case's panel), or where the listed assets are not part of the Asset or Endpoint inventories. When the assets listed are not part of the inventories, the asset string is typically non-clickable. In some cases, such as for identity-related issues, assets may open a dedicated **User Risk View**, which differs from the standard inventories panels. In the **Issues** and **Cases** tables, such items can be identified by empty values in the following columns: Asset IDs, Target Agent Identifier, and Source Agent Identifier.
|
| Endpoints | Set the **Scope** by selecting one of the following:

- **No endpoints**: Defines access to no endpoints with no ability to view their related agent management and enterprise policies. Visibility of a case or issue is determined by the presence of associated entities:

- If a case or issue is associated with only an endpoint agent OR only an asset, it is visible only if that specific entity is within the user's scope and the domain is in scope.

- If a case or issue is associated with both an endpoint agent AND an asset, it is visible if either the endpoint agent OR the asset is within the user's scope and the domain is in scope.

- If a case or issue has no associated endpoint agent or asset, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting.

- **All endpoints**: Defines access to all endpoints with the ability to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.

- **Select specific (at least one required)**: Defines specific access to all endpoint groups by selecting **Endpoint Groups** or all endpoint tags by selecting **Endpoint Tags** to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.

|
| Datasets Rows | Configure a `filter` to define the specific subset of rows a user is allowed to access in each raw dataset. A raw dataset is every dataset where Palo Alto Networks data is ingested out-of-the-box or third-party data is ingested using a configured dedicated collector, also called a data source. This filter configuration does not impact the visibility of cases and issues.
Follow these steps to configure a `filter`:
1. For datasets where no `filter` is defined, determine how to set the When no filter is defined option as either:

- **No rows are accessible** (default): Without a configured `filter`, no rows are accessible. Users can query the datasets in Cortex Query Language (XQL) as they have access, but the results will be empty.

- **All rows are accessible**: Without a configured `filter`, all rows are accessible. Users can query the datasets in Cortex Query Language (XQL) as they have access, and view all results.

**Note**
When defining a filter for row-level scoping on raw datasets, queries based on the Cortex Data Model (XDM) are not supported. XDM queries return specific rows only when **All rows are accessible** is selected and no filter is defined in the **Datasets Rows** scoping area. Otherwise, no rows are returned.
2. Define any filters for the applicable datasets listed in the table:
a. Scroll down the list of datasets to the dataset you want to apply a `filter` on, and click the **Edit Scope** icon.
b. In the **Define what rows are accessible** window, continue to write the query for the `filter` in the query box (where the syntax is a limited subset of XQL) to limit the data rows for the selected dataset according to the access permissions you want the user to have. The beginning of the query is already defined before the query box, and there is no need to include this in your query.
**Important**
For optimal performance, we recommend using a single field in the `filter` definition and simple comparison operators.
**Supported syntax**
**Fields**
You can define the rest of the `filter` in the query box, where only the following system fields are supported: `_broker_device_id`, `_broker_device_ip`, `_broker_device_name`, `_collector_id`, `_collector_ip`, `_collector_name`, `_collector_type`, `_device_id`, `_final_reporting_device_ip`, `_final_reporting_device_name`, `_log_type`, `_product`, `_scope`, `_reporting_device_ip`, `_reporting_device_name`, and `_vendor`.
For more information on these fields, see the table that describes all the fields in the `metrics_source` dataset and `metrics_view` preset in [Overview of data ingestion metrics](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/overview-of-data-ingestion-metrics.md). For more information on the `_scope` field (relevant when `_scope` is defined in the Parsing Rule), see Scenario 3: Supported fields don't provide the necessary segmentation.
**Comparison operators**
The following comparison operators are supported:

- Exact matches (`=`, `!=`)

- Comparing numerical values (`>`, `&#x3C;`, `>=`, `&#x3C;=`)

- Checking membership in lists (`in`)

- Querying arrays (`array_contains`)

- Partial matches (`contains`, `starts_with`): Using this operator has additional performance overhead, and we recommend avoiding its use.

**Example**
If you only want a user to be able to access rows in the `pan_dds_raw` dataset, when the `_collector_name` is `bu2_collector`, you'd have to define the `filter` in the query box as:
`_collector_name = “bu2_collector”`
c. (Optional) Set the **Time frame** for the query. The default is **Last 1 day**.
d. (Optional) You can preview the query results displayed based on your defined query by clicking **Preview**. You can edit your query until you're satisfied with the output. By default, the query results are limited to 1000 records.
e. When you are finished, click **Done**.
The **Scope** field for the dataset that you added the filter on is updated with the query.
**Example**
In the above example, the **Scope** field displays `_collector_name = “bu2_collector”`.
|

### Important
By default, **Enable Scope Based Access Control** is disabled in Settings → Configurations → General → **Server Settings**, and granular scoping is not enforced. Before enabling SBAC, we recommend that an administrator or a user with **Access Management** permissions first ensure that the users, user groups, and API Keys defined in Cortex XSIAM are granted the required access by assigning the relevant scopes. For more information, see Manage user scope.

[/only]

[only CLOUD-PM]

| Scoping Area | Granular Scoping Configurations |
|---|---|
| Assets | Set the **Scope** by selecting one of the following: **No assets**: No asset is accessible.; **All assets**: Defines access to all assets.; **Select asset groups**: Defines access to the specific assets associated with the Asset Groups selected, and to view all their related cases, issues, and findings for these specific assets and Asset Groups. Under **Select asset groups**, define the specific asset groups that you want to grant access. Only Asset Groups relevant for scoping are listed, which are asset groups that are using only the asset attributes listed in [Manage user scope](../../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md) (under **Understand scoping** → **Scoping Areas** → **Assets**). The scoping of assets also affects the scoping of cases, issues, and findings. **Note** Visibility of Security domain Issues that refer to assets with agents is controlled by the **Endpoints** scoping configuration. |
| Cases and Issues | Set the **Scope** by selecting one of the following: **No cases and issues**: Defines access to no cases and issues.; **All cases and issues**: Defines access to all cases and issues. Users can view cases or issues referencing assets within their scope. Use the **Assets** section to define which assets are in scope.; **Select domains**: Defines access to the domains selected to view their related cases and issues. Under **Select domains**, define the specific domains that you want to grant access. Users can only view cases or issues referencing assets and endpoints within their scope. Use the **Assets** section to define which assets are in scope. When selecting **All cases and issues** or **Select domains**, you can separately configure access to issues and cases that lack an asset reference or where the referenced asset is not in **All Assets** and **All Endpoints** inventories. To provide access, select the **Allow access to cases and issues that are not referencing known assets or endpoints** checkbox. Once selected, you can specifically control which users have access to issues and cases that lack **Affected Assets** (as seen in the issue’s panel) and **Assets** (as seen in the case's panel), or where the listed assets are not part of the Asset or Endpoint inventories. When the assets listed are not part of the inventories, the asset string is typically non-clickable. In some cases, such as for identity-related issues, assets may open a dedicated **User Risk View**, which differs from the standard inventories panels. In the **Issues** and **Cases** tables, such items can be identified by empty values in the following columns: Asset IDs, Target Agent Identifier, and Source Agent Identifier. |
| Endpoints | Set the **Scope** by selecting one of the following: **No endpoints**: Defines access to no endpoints with no ability to view their related agent management and enterprise policies.; **All endpoints**: Defines access to all endpoints with the ability to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.; **Select specific (at least one required)**: Defines specific access to all endpoint groups by selecting **Endpoint Groups** or all endpoint tags by selecting **Endpoint Tags** to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility. |

[/only]

[only CLOUD-RT]

### Important
Before configuring, ensure that you review **Understand scoping** in the Manage user scope section.

| Scoping Area | Granular Scoping Configurations |
|---|---|
| Assets | Set the **Scope** by selecting one of the following: **No assets**: No asset is accessible.; **All assets**: Defines access to all assets.; **Select asset groups**: Defines access to the specific assets associated with the Asset Groups selected, and to view all their related cases, issues, and findings for these specific assets and Asset Groups. Under **Select asset groups**, define the specific asset groups that you want to grant access. Only Asset Groups relevant for scoping are listed, which are asset groups that are using only the asset attributes listed in [Manage user scope](../../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope~cloud-rt.md) (under **Understand scoping** → **Scoping Areas** → **Assets**). The scoping of assets also affects the scoping of cases, issues, and findings. Visibility of a case or issue is determined by the presence of associated entities. If a case or issue is associated with only an asset OR only an endpoint agent, it is visible only if that specific entity is within the user's scope and the domain is in scope. If a case or issue is associated with both an asset AND an endpoint agent, it is visible if either the asset OR the endpoint agent is within the user's scope and the domain is in scope.If a case or issue has no associated asset or endpoint agent, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting. **Note** Visibility of Security domain Issues that refer to assets with agents is controlled by the **Endpoints** scoping configuration. |
| Cases and Issues | Set the **Scope** by selecting one of the following: **No cases and issues**: Defines access to no cases and issues.; **All cases and issues**: Defines access to all cases and issues. Access is granted if the domain is in scope and either an associated asset OR endpoint agent is in scope. Use the **Assets** and **Endpoints** sections to define which entities are in scope.; **Select domains**: Defines access to the domains selected to view their related cases and issues. Under **Select domains**, define the specific domains that you want to grant access. Users can only view cases or issues that belong to a domain for which the user has a scope, and where either the referenced asset or endpoint agent is within their scope. Use the **Assets**, **Endpoints**, and **Cases and Issues** (Select domains) sections to define which entities and domains are in scope. When selecting **All cases and issues** or **Select domains**, you can separately configure access to issues and cases that lack an asset reference or where the referenced asset is not in **All Assets** and **All Endpoints** inventories. To provide access, select the **Allow access to cases and issues that are not referencing known assets or endpoints** checkbox. Once selected, you can specifically control which users have access to issues and cases that lack **Affected Assets** (as seen in the issue’s panel) and **Assets** (as seen in the case's panel), or where the listed assets are not part of the Asset or Endpoint inventories. When the assets listed are not part of the inventories, the asset string is typically non-clickable. In some cases, such as for identity-related issues, assets may open a dedicated **User Risk View**, which differs from the standard inventories panels. In the **Issues** and **Cases** tables, such items can be identified by empty values in the following columns: Asset IDs, Target Agent Identifier, and Source Agent Identifier. |
| Endpoints | Set the **Scope** by selecting one of the following: **No endpoints**: Defines access to no endpoints with no ability to view their related agent management and enterprise policies. Visibility of a case or issue is determined by the presence of associated entities: If a case or issue is associated with only an endpoint agent OR only an asset, it is visible only if that specific entity is within the user's scope and the domain is in scope.; If a case or issue is associated with both an endpoint agent AND an asset, it is visible if either the endpoint agent OR the asset is within the user's scope and the domain is in scope.; If a case or issue has no associated endpoint agent or asset, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting. ; **All endpoints**: Defines access to all endpoints with the ability to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.; **Select specific (at least one required)**: Defines specific access to all endpoint groups by selecting **Endpoint Groups** or all endpoint tags by selecting **Endpoint Tags** to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility. |

[/only]

[only DSPM]

### Important
Before configuring, ensure that you review Understand scoping.

| Scoping Area | Granular Scoping Configurations |
|---|---|
| Assets | Set the **Scope** by selecting one of the following: **No assets**: No asset is accessible.; **All assets**: Defines access to all assets.; **Select asset groups**: Defines access to the specific assets associated with the Asset Groups selected, and to view all their related cases, issues, and findings for these specific assets and Asset Groups. Under **Select asset groups**, define the specific asset groups that you want to grant access. Only Asset Groups relevant for scoping are listed, which are asset groups that are using only the asset attributes listed in Manage user scope (under **Understand scoping** → **Scoping Areas** → **Assets**). The scoping of assets also affects the scoping of cases, issues, and findings. **Note** Visibility of Security domain Issues that refer to assets with agents is controlled by the **Endpoints** scoping configuration. |
| Cases and Issues | Set the **Scope** by selecting one of the following: **No cases and issues**: Defines access to no cases and issues.; **All cases and issues**: Defines access to all cases and issues. Users can view cases or issues referencing assets within their scope. Use the **Assets** section to define which assets are in scope.; **Select domains**: Defines access to the domains selected to view their related cases and issues. Under **Select domains**, define the specific domains that you want to grant access. Users can only view cases or issues referencing assets and endpoints within their scope. Use the **Assets** section to define which assets are in scope. When selecting **All cases and issues** or **Select domains**, you can separately configure access to issues and cases that lack an asset reference or where the referenced asset is not in **All Assets** and **All Endpoints** inventories. To provide access, select the **Allow access to cases and issues that are not referencing known assets or endpoints** checkbox. Once selected, you can specifically control which users have access to issues and cases that lack **Affected Assets** (as seen in the issue’s panel) and **Assets** (as seen in the case's panel), or where the listed assets are not part of the Asset or Endpoint inventories. When the assets listed are not part of the inventories, the asset string is typically non-clickable. In some cases, such as for identity-related issues, assets may open a dedicated **User Risk View**, which differs from the standard inventories panels. In the **Issues** and **Cases** tables, such items can be identified by empty values in the following columns: Asset IDs, Target Agent Identifier, and Source Agent Identifier. |
| Endpoints | Set the **Scope** by selecting one of the following: **No endpoints**: Defines access to no endpoints with no ability to view their related agent management and enterprise policies.; **All endpoints**: Defines access to all endpoints with the ability to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.; **Select specific (at least one required)**: Defines specific access to all endpoint groups by selecting **Endpoint Groups** or all endpoint tags by selecting **Endpoint Tags** to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility. |

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

### Important
By default, **Enable Scope Based Access Control** is disabled in Settings → Configurations → General → **Server Settings**, and granular scoping is not enforced. Before enabling SBAC, we recommend that an administrator or a user with **Access Management** permissions first ensures that the users, user groups, and API Keys defined in Cortex are granted the required access by assigning the relevant scopes. For more information, see [Manage user scope](../../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

[/only]

7. Click Save.

**Import multiple users**

Use a CSV file to import users who belong to a Customer Support Portal account, and assign them roles that are defined in Cortex. You can use the CSV template provided in Cortex, or prepare a CSV file from scratch.

1. Select **Settings** → **Configurations** → **Access Management** → **Users**.
2. Click **Import Multiple User Roles**.
3. Do one of the following:
   * To use the CSV template, click **Download example file**, and replace the example values with your values.
   * Prepare a CSV file from scratch. Make sure the file includes these columns:
     * User email: Email address of the user belonging to a Customer Support Portal account, for example, john.smith1@exampleCompany.com.
     * Role name: Name of the role that you want to assign to this user, for example, Privileged Responder. The role must already exist in Cortex.
     * Is an account role: A boolean value that defines whether the user is designated with an Account Admin role in Cortex Gateway. Set the value to TRUE; otherwise, the value is set to FALSE (default).
4. Locate the file and drag it to the dialog box.
5. Click **Import**.

**View user permissions**

View all of the permissions currently assigned to a user.

1. Select **Settings** → **Configurations** → **Access Management** → **Users**.
2.  Right-click the relevant user, and select **Edit User Permissions**.

### Tip
To apply the same settings to multiple users, select them, and then right-click and select **Edit User Permissions**.

[only XSIAM]

3. In the **Role** tab, under **Show Accumulated Permissions**, do one of the following:
   * Select all to view the combined permissions for every role and user group assigned to the user.
   * Select a specific role assigned to the user to view the available permissions for that role.
4. Under **Components**, expand each list to view the permissions to the various Cortex XSIAM components.
5.  Under **Datasets**, there are two possibilities for viewing a user's dataset access permissions:

    * When dataset access management is enabled and the user has access to certain Cortex Query Language (XQL) datasets, the datasets are listed.
    * When dataset access management is disabled and users have access to all XQL datasets, the text **No dataset has been selected** is displayed.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

3. In the **Role** tab, under **Show Accumulated Permissions**, do one of the following:
   * Select all to view the combined permissions for every role and user group assigned to the user.
   * Select a specific role assigned to the user to view the available permissions for that role.
4. Under **Components**, expand each list to view the permissions to the various Cortex components.
5. Under **Datasets**, there are two possibilities for viewing a user's dataset access permissions:
   * When dataset access management is enabled and the user has access to certain Cortex Query Language (XQL) datasets, the datasets are listed.
   *   When dataset access management is disabled and users have access to all XQL datasets, the text **No dataset has been selected** is displayed.

[/only]

#### Note
User-managed datasets (User, Lookup, Dataset Views, and Correlation) are no longer listed here. They are managed using the **Dataset Management** page and per-object sharing.

[only XSIAM]

6. To view the granular scoping configurations granted to the user role, click the **Scope** tab, and under **Scope Definition**, expand the scoping areas to view the settings by clicking the chevron icon (**>**) beside the scoping area title. The scoping areas include Assets, Cases and Issues, Endpoints, and Datasets Rows.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

6. To view the granular scoping configurations granted to the user role, click the **Scope** tab, and under **Scope Definition**, expand the scoping areas to view the settings by clicking the chevron icon (**>**) beside the scoping area title. The scoping areas include Assets, Cases and Issues, and Endpoints.

[/only]

**Hide user**

There might be instances where you want to hide a user from the list of users, for example, a user that has a Customer Support Portal Super User role but isn't active on your Cortex tenant. After you hide a user, they will no longer be displayed in the list of users when **Show User Subset** is selected on the **Users** page. Non-administrator users with **Access Management** permissions can hide any user, including those assigned the **Instance Administrator** role.

1. Select **Settings** → **Configurations** → **Access Management** → **Users**.
2. Right-click the relevant user, and select **Hide User**.

**Add user to a user group**

1. Select **Settings** → **Configurations** → **Access Management** → **Users**.
2.  Right-click the relevant user, and select **Edit User Permissions**.

### Tip
To apply the same settings to multiple users, select them, and then right-click and select **Edit User Permissions**.

3. Under **User Groups**, add the user to a group.
4. Click **Save**.

**Deactivate user**

You cannot deactivate a user who has an Account Admin role.

1. Select **Settings** → **Configurations** → **Access Management** → **Users**.
2. Right-click the relevant user, and select **Deactivate User**.
3. Click **Deactivate**.

**Remove role assigned to user**

You cannot remove a user who has an Account Admin role.

1. Select **Settings** → **Configurations** → **Access Management** → **Users**.
2. Right-click the relevant user, and select **Remove User Role**.
3. Click **Remove**.

For more details, see the following topics:

[only XSIAM]

* [Set up users, groups, and roles](../../deployment-steps/set-up-users-and-roles.md)
* [Manage Cortex XSIAM user groups](../../deployment-steps/set-up-users-and-roles/user-group-management.md)
* [Assign user roles and groups](../../deployment-steps/set-up-users-and-roles/assign-user-roles-and-groups.md)
* Manage user roles and access management
* [Manage user scope](manage-user-scope.md)

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

* [Set up users, groups, and roles](../../../onboard-and-configure/deployment-steps-and-checklist/set-up-users-and-roles.md)
* [User group management](../../../onboard-cortex-xdr/deployment-steps/set-up-users-and-roles/user-group-management.md)
* [Assign user roles and groups](../../../onboard-cortex-xdr/deployment-steps/set-up-users-and-roles/assign-user-roles-and-groups.md)
* Manage user roles and access management
* [Manage user scope](../../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md)

[/only]
