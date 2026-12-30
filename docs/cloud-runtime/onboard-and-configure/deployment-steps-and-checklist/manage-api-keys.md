# Manage API keys

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Manage API keys
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/manage-api-keys
Products: cortex-cloud-runtime, cortex-cloud
Summary: Create, manage, and revoke Cortex Cloud API keys for secure programmatic access.
API keys are used to manage and secure API interactions. An API key is essentially a unique string of alphanumeric characters that acts as a credential, allowing a specific user or application to access and interact with a particular API. When you request data or perform an action through an API call, you must include this API key in the header. Cortex Cloud then verifies the key's authenticity and, if valid, grants the requested access.

### API key visibility and management

API key visibility is determined by your permissions:

* **Account/Instance Administrators and users with Access Management permissions**: You can view all API keys across the tenant.
* **Other users**: You can view only the API keys you have created.

**How to create an API key**

1. Select **Settings** → **Configurations** → **Integrations** → **API Keys** → **New Key**.
2. In the **Role** tab, perform for the following:
   1. Under **Security Level**, select the type of API Key you want to generate: **Advanced** or **Standard**. The Advanced API key hashes the key using a nonce, a random string, and a timestamp to prevent replay attacks. cURL does not support this but it is suitable with scripts.
   2.  Under **Role**, select the desired level of access for this key. You can select from predefined roles or custom roles. Roles are available according to what was defined in either the Cortex Gateway or Cortex Cloud Access Management. While administrators can assign any role to an API key, non-administrator users are restricted to roles already assigned to them. You can view the configuration of the role selected by expanding the sections under **Components**. For more information, see [Assign user roles and groups](set-up-users-and-roles/assign-user-roles-and-groups.md).

       &gt; **Warning:**
&gt; ImportantEnsure the selected role has the appropriate **Credentials** permission. If you select a role where **Credentials** is set to **None**, such as the predefined CLI Role, any API calls made using this key that attempt to fetch, list, create, or modify stored credentials will return a 403 Forbidden error.

   3. (Optional) Under **Comment**, provide a comment that describes the purpose of the API key.
   4. (Optional) If you want to define a time limit on the API key authentication, select **Enable Expiration Date**, and select the expiration date and time. You can track the expiration date of each API key in the **API Keys** page. In addition, Cortex Cloud displays a API Key Expiration notification in the Notification Center one week and one day prior to the defined expiration date.
3.  Review or configure granular scoping for Scope-Based Access Control (SBAC).

    1.  **Granular scoping by administrators**: If you are an Account/Instance Administrator permissions, click the **Scope** tab, expand the relevant scoping areas, and define the granular access levels for the API key. The following table explains the options available to configure:

        &gt; **Warning:**
&gt; ImportantBefore configuring, ensure you review [Understand scoping](../post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

    2. **Automatic scoping for non-administrators**: If you are a non-administrator user (including those with **Access Management** permissions), the API key automatically inherits your existing scope when created or edited. The **Scope** tab is read-only.

**Assets**
- Granular Scoping Configurations: Set the **Scope** by selecting one of the following:
- **No assets**: No asset is accessible.
- **All assets**: Defines access to all assets.
- **Select asset groups**: Defines access to the specific assets associated with the Asset Groups selected, and to view all their related cases, issues, and findings for these specific assets and Asset Groups. Under **Select asset groups**, define the specific asset groups that you want to grant access. Only Asset Groups relevant for scoping are listed, which are asset groups that are using only the asset attributes listed in [Manage user scope](../post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md) (under **Understand scoping** → **Scoping Areas** → **Assets**).
The scoping of assets also affects the scoping of cases, issues, and findings.
Visibility of a case or issue is determined by the presence of associated entities. If a case or issue is associated with only an asset OR only an endpoint agent, it is visible only if that specific entity is within the user's scope and the domain is in scope. If a case or issue is associated with both an asset AND an endpoint agent, it is visible if either the asset OR the endpoint agent is within the user's scope and the domain is in scope.If a case or issue has no associated asset or endpoint agent, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting.
&gt; **Note:**
&gt; Visibility of Security domain Issues that refer to assets with agents is controlled by the **Endpoints** scoping configuration.
                                                                                                                                                                                                                                                                                                                                              |
    | Cases and Issues | Set the **Scope** by selecting one of the following:
- **No cases and issues**: Defines access to no cases and issues.
- **All cases and issues**: Defines access to all cases and issues. Users can view cases or issues where either the referenced asset OR endpoint agent is in scope. Use the **Assets** and **Endpoints** sections to define which entities are in scope.
- **Select domains**: Defines access to the domains selected to view their related cases and issues. Under **Select domains**, define the specific domains that you want to grant access. Users can only view cases or issues that belong to a domain for which the user has a scope, and where either the referenced asset or endpoint agent is within their scope. Use the **Assets**, **Endpoints**, and **Cases and Issues** (Select domains) sections to define which entities and domains are in scope.
When selecting **All cases and issues** or **Select domains**, you can separately configure access to issues and cases that lack an asset reference or where the referenced asset is not in **All Assets** and **All Endpoints** inventories. To provide access, select the **Allow access to cases and issues that are not referencing known assets or endpoints** checkbox. Once selected, you can specifically control which users have access to issues and cases that lack **Affected Assets** (as seen in the issue’s panel) and **Assets** (as seen in the case's panel), or where the listed assets are not part of the Asset or Endpoint inventories. When the assets listed are not part of the inventories, the asset string is typically non-clickable. In some cases, such as for identity-related issues, assets may open a dedicated **User Risk View**, which differs from the standard inventories panels. In the **Issues** and **Cases** tables, such items can be identified by empty values in the following columns: Asset IDs, Target Agent Identifier, and Source Agent Identifier.
 |
    | Endpoints        | Set the **Scope** by selecting one of the following:
- **No endpoints**: Defines access to no endpoints with no ability to view their related agent management and enterprise policies.Visibility of a case or issue is determined by the presence of associated entities: - If a case or issue is associated with only an endpoint agent OR only an asset, it is visible only if that specific entity is within the user's scope and the domain is in scope. - If a case or issue is associated with both an endpoint agent AND an asset, it is visible if either the endpoint agent OR the asset is within the user's scope and the domain is in scope. - If a case or issue has no associated endpoint agent or asset, visibility depends on the domain scope and the **Allow access to cases and issues that are not referencing known assets or endpoints** setting.
- **All endpoints**: Defines access to all endpoints with the ability to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.
- **Select specific (at least one required)**: Defines specific access to all endpoint groups by selecting **Endpoint Groups** or all endpoint tags by selecting **Endpoint Tags** to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

    &gt; **Note:**
&gt; ImportantBy default, **Enable Scope Based Access Control** is disabled in Settings → Configurations → General → **Server Settings**, and granular scoping is not enforced. Before enabling SBAC, we recommend that an administrator or a user with **Access Management** permissions first ensures that the users, user groups, and API Keys defined in Cortex Cloud are granted the required access by assigning the relevant scopes. For more information, see [Manage user scope](../post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

4. Click **Generate** to generate the API key.
5.  Copy the generated API key and click **Done**.

    &gt; **Note:**
&gt; ImportantYou will not be able to view the API key again after you complete this step. Ensure that you copy the API key before closing the notification.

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
