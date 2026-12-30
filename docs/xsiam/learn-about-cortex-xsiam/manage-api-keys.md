# Manage API keys

Path: Cortex XSIAM Documentation > Learn about Cortex XSIAM > Manage API keys
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/learn-about-cortex-xsiam/manage-api-keys
Products: cortex-xsiam, admin
Summary: Learn to create and manage Cortex XSIAM API keys, roles, expiration, scopes, and credential permissions.
API keys are used to manage and secure API interactions. An API key is essentially a unique string of alphanumeric characters that acts as a credential, allowing a specific user or application to access and interact with a particular API. When you request data or perform an action through an API call, you must include this API key in the header. Cortex XSIAM then verifies the key's authenticity and, if valid, grants the requested access.

### API key visibility and management

API key visibility is determined by your permissions:

* **Account/Instance Administrators and users with Access Management permissions**: You can view all API keys across the tenant.
* **Other users**: You can view only the API keys you have created.

**How to create an API key**

1. Select **Settings** → **Configurations** → **Integrations** → **API Keys** → **New Key**.
2. In the **Role** tab, perform the following:
   1. Under **Security Level**, select the type of API Key you want to generate: **Advanced** or **Standard**. The Advanced API key hashes the key using a nonce, a random string, and a timestamp to prevent replay attacks. cURL does not support this, but it is suitable for scripts.
   2.  Under **Role**, select the desired level of access for this key. You can select from predefined roles or custom roles. Roles are available according to what was defined in either the Cortex Gateway or Cortex XSIAM Access Management. While administrators can assign any role to an API key, non-administrator users are restricted to roles already assigned to them. You can view the configuration of the role selected by expanding the sections under **Components**. For more information, see [Assign user roles and groups](../onboard-cortex-xsiam/deployment-steps/set-up-users-and-roles/assign-user-roles-and-groups.md).

       &gt; **Warning:**
&gt; Ensure the selected role has the appropriate **Credentials** permission. If you select a role where **Credentials** is set to **None**, such as the predefined CLI Role, any API calls made using this key that attempt to fetch, list, create, or modify stored credentials will return a 403 Forbidden error.

   3. (Optional) Under **Comment**, provide a comment that describes the purpose of the API key.
   4. (Optional) If you want to define a time limit on the API key authentication, select **Enable Expiration Date**, and select the expiration date and time. You can track the expiration date of each API key in the **API Keys** page. In addition, Cortex XSIAM displays an API Key Expiration notification in the Notification Center one week and one day before the defined expiration date.
3.  Review or configure granular scoping for Scope-Based Access Control (SBAC).

    1.  **Granular scoping by administrators**: If you are an Account/Instance Administrator permissions, click the **Scope** tab, expand the relevant scoping areas, and define the granular access levels for the API key. The following table explains the options available to configure:

        &gt; **Warning:**
&gt; ImportantBefore configuring, ensure you review **Understand scoping** in the [Manage user scope](../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-scope.md) section.

    2. **Automatic scoping for non-administrators**: If you are a non-administrator user (including those with **Access Management** permissions), the API key automatically inherits your existing scope when created or edited. The **Scope** tab is read-only.

    - Assets: **No assets**: No asset is accessible.
- Assets: **All assets**: Defines access to all assets.
- Assets: **Select asset groups**: Defines access to the specific assets associated with the Asset Groups selected, and to view all their related cases, issues, and findings for these specific assets and Asset Groups. Under **Select asset groups**, define the specific asset groups that you want to grant access. Only Asset Groups relevant for scoping are listed, which are asset groups that are using only the asset attributes listed in [Manage user scope](../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-scope.md) (under **Understand scoping** → **Scoping Areas** → **Assets**).
- Cases and Issues: **No cases and issues**: Defines access to no cases and issues.
- Cases and Issues: **All cases and issues**: Defines access to all cases and issues. Users can view cases or issues referencing assets within their scope. Use the **Assets** section to define which assets are in scope.
- Cases and Issues: **Select domains**: Defines access to the domains selected to view their related cases and issues. Under **Select domains**, define the specific domains that you want to grant access. Users can only view cases or issues that belong to a domain for which the user has a scope, and where either the referenced asset or endpoint agent is within their scope. Use the **Assets**, **Endpoints**, and **Cases and Issues** (Select domains) sections to define which entities and domains are in scope.
- Endpoints: **No endpoints**: Defines access to no endpoints with no ability to view their related agent management and enterprise policies.Visibility of a case or issue is determined by the presence of associated entities: - If a case or issue is associated with only an endpoint agent OR only an asset, it is visible only if that specific entity is within the user's scope and the domain is in scope. - If a case or issue is associated with both an endpoint agent AND an asset, it is visible if either the endpoint agent OR the asset is within the user's scope and the domain is in scope. - If a case or issue has no associated endpoint agent or asset, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting.
- Endpoints: If a case or issue is associated with only an endpoint agent OR only an asset, it is visible only if that specific entity is within the user's scope and the domain is in scope.
- Endpoints: If a case or issue is associated with both an endpoint agent AND an asset, it is visible if either the endpoint agent OR the asset is within the user's scope and the domain is in scope.
- Endpoints: If a case or issue has no associated endpoint agent or asset, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting.
- Endpoints: **All endpoints**: Defines access to all endpoints with the ability to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.
- Endpoints: **Select specific (at least one required)**: Defines specific access to all endpoint groups by selecting **Endpoint Groups** or all endpoint tags by selecting **Endpoint Tags** to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.
- Datasets Rows: **No rows are accessible** (default): Without a configured `filter`, no rows are accessible. Users can query the datasets in Cortex Query Language (XQL) as they have access, but the results will be empty.
- Datasets Rows: **All rows are accessible**: Without a configured `filter`, all rows are accessible. Users can query the datasets in Cortex Query Language (XQL) as they have access, and view all results.
- Datasets Rows: Scroll down the list of datasets to the dataset you want to apply a `filter` on, and click the **Edit Scope** icon.
- Datasets Rows: In the **Define what rows are accessible** window, continue to write the query for the `filter` in the query box (where the syntax is a limited subset of XQL) to limit the data rows for the selected dataset according to the access permissions you want the user to have. The beginning of the query is already defined before the query box, and there is no need to include this in your query.**Important** For optimal performance, we recommend using a single field in the `filter` definition and simple comparison operators. **Supported syntax:** **Fields** You can define the rest of the `filter` in the query box, where only the following system fields are supported: `_broker_device_id`, `_broker_device_ip`, `_broker_device_name`, `_collector_id`, `_collector_ip`, `_collector_name`, `_collector_type`, `_device_id`, `_final_reporting_device_ip`, `_final_reporting_device_name`, `_log_type`, `_product`, `_scope`, `_reporting_device_ip`, `_reporting_device_name`, and `_vendor`. For more information on these fields, see the table that describes all the fields in the `metrics_source` dataset and `metrics_view` preset in [Overview of data ingestion metrics](../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/overview-of-data-ingestion-metrics.md). For more information on the `_scope` field (relevant when `_scope` is defined in the Parsing Rule), see [Scenario 3: Supported fields don't provide the necessary segmentation](../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-scope.md). **Comparison operators** The following comparison operators are supported: - Exact matches (`=`, `!=`) - Comparing numerical values (`&gt;`, `&lt;`, `&gt;=`, `&lt;=`) - Checking membership in lists (`in`) - Querying arrays (`array_contains`) - Partial matches (`contains`, `starts_with`): Using this operator has additional performance overhead, and we recommend avoiding its use.
**Example** If you only want a user to be able to access rows in the `pan_dds_raw` dataset, when the `_collector_name` is `bu2_collector` , you'd have to define the `filter` in the query box as: ``` _collector_name = “bu2_collector” ```
- Datasets Rows: Exact matches (`=`, `!=`)
- Datasets Rows: Comparing numerical values (`&gt;`, `&lt;`, `&gt;=`, `&lt;=`)
- Datasets Rows: Checking membership in lists (`in`)
- Datasets Rows: Querying arrays (`array_contains`)
- Datasets Rows: Partial matches (`contains`, `starts_with`): Using this operator has additional performance overhead, and we recommend avoiding its use.
- Datasets Rows: (Optional) Set the **Time frame** for the query. The default is **Last 1 day**.
- Datasets Rows: (Optional) You can preview the query results displayed based on your defined query by clicking Preview. You can edit your query until you're satisfied with the output. By default, the query results are limited to 1000 records.
- Datasets Rows: When you are finished, click Done. The Scope field for the dataset that you added the filter on is updated with the query.**Example** In the above example, the Scope field displays `_collector_name = “bu2_collector”`.

    &gt; **Note:**
&gt; By default, **Enable Scope Based Access Control** is disabled in Settings → Configurations → General → **Server Settings**, and granular scoping is not enforced. Before enabling SBAC, we recommend that an administrator or a user with **Access Management** permissions first ensure that the users, user groups, and API Keys defined in Cortex XSIAM are granted the required access by assigning the relevant scopes. For more information, see [Manage user scope](../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-scope.md).

4. Click **Generate** to generate the API key.
5.  Copy the generated API key and click **Done**.

    &gt; **Note:**
&gt; You will not be able to view the API key again after you complete this step. Ensure that you copy the API key before closing the notification.

**Actions available on API Keys**

Below are some of the main pivot (right-click) options for actions available on each API key listed in the API Keys table. Only tasks that need further explanation are explained below.

| Action | Description |
| --- | --- |
| View Examples | Copies the Python 3 example, so you can edit it to set up your own API calls. |
| Copy text to clipboard / Copy entire row | Copies the value of an API setting, such as the ID, to the clipboard by right-clicking the setting and selecting **Copy text to clipboard**. You can copy all the settings of an API key by right-clicking and selecting **Copy entire row**. |
| Filter API keys | Filters the API keys by selecting one of the filter options, such as **Show rows 30 days prior to...**. You can then adjust the filter options to filter the API keys according to all the available fields. |

**API enforcement for credentials**

If an API key is assigned a role with **Credentials** set to **None**:

* **Data access**: `GET` or `List` calls to credential endpoints will fail.
* **Modification**: `POST`, `PUT`, or `DELETE` calls to create or update credentials will fail.
* **Automation**: Any scripts or external integrations using this API key to retrieve secrets from the credential store will return an unauthorized error.
