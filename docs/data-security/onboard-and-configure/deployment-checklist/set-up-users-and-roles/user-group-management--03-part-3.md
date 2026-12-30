# User group management

Path: Cortex Data Security Documentation > Onboard and configure > Deployment checklist > Set up users, groups, and roles > User group management
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/deployment-checklist/set-up-users-and-roles/user-group-management
Products: cortex-data-security
Summary: Create and manage user groups, roles, and scopes.
Part: 3 of 3
**Assets**
- Granular Scoping Configurations: Set the **Scope** by selecting one of the following:
- **No assets**: No asset is accessible.
- **All assets**: Defines access to all assets.
- **Select asset groups**: Defines access to the specific assets associated with the Asset Groups selected, and to view all their related cases, issues, and findings for these specific assets and Asset Groups. Under **Select asset groups**, define the specific asset groups that you want to grant access. Only Asset Groups relevant for scoping are listed, which are asset groups that are using only the asset attributes listed in Manage user scope (under **Understand scoping** → **Scoping Areas** → **Assets**).
The scoping of assets also affects the scoping of cases, issues, and findings.
&gt; **Note:**
&gt; Visibility of Security domain Issues that refer to assets with agents is controlled by the **Endpoints** scoping configuration.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
        | Cases and Issues | Set the **Scope** by selecting one of the following:
- **No cases and issues**: Defines access to no cases and issues.
- **All cases and issues**: Defines access to all cases and issues. Users can view cases or issues referencing assets within their scope. Use the **Assets** section to define which assets are in scope.
- **Select domains**: Defines access to the domains selected to view their related cases and issues. Under **Select domains**, define the specific domains that you want to grant access. Users can only view cases or issues referencing assets and endpoints within their scope. Use the **Assets** section to define which assets are in scope.
When selecting **All cases and issues** or **Select domains**, you can separately configure access to issues and cases that lack an asset reference or where the referenced asset is not in **All Assets** and **All Endpoints** inventories. To provide access, select the **Allow access to cases and issues that are not referencing known assets or endpoints** checkbox. Once selected, you can specifically control which users have access to issues and cases that lack **Affected Assets** (as seen in the issue’s panel) and **Assets** (as seen in the case's panel), or where the listed assets are not part of the Asset or Endpoint inventories. When the assets listed are not part of the inventories, the asset string is typically non-clickable. In some cases, such as for identity-related issues, assets may open a dedicated **User Risk View**, which differs from the standard inventories panels. In the **Issues** and **Cases** tables, such items can be identified by empty values in the following columns: Asset IDs, Target Agent Identifier, and Source Agent Identifier.
 |
        | Endpoints        | Set the **Scope** by selecting one of the following:
- **No endpoints**: Defines access to no endpoints with no ability to view their related agent management and enterprise policies.
- **All endpoints**: Defines access to all endpoints with the ability to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.
- **Select specific (at least one required)**: Defines specific access to all endpoint groups by selecting **Endpoint Groups** or all endpoint tags by selecting **Endpoint Tags** to view their related agent management and enterprise policies. This configuration can impact the visibility of related **Security** domain **Cases and Issues**, but will not affect asset visibility.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

    &gt; **Note:**
&gt; ImportantBy default, **Enable Scope Based Access Control** is disabled in Settings → Configurations → General → **Server Settings**, and granular scoping is not enforced. Before enabling SBAC, we recommend that an administrator or a user with **Access Management** permissions first ensures that the users, user groups, and API Keys defined in Cortex Data Security are granted the required access by assigning the relevant scopes. For more information, see Manage user scope.

4. Click **Create** to create the user group.

**How to create a user group by importing an active directory group**

&gt; **Note:** ### Note
&gt;
&gt; **Note:** To automatically synchronize group membership with your organization's Active Directory, you can import an AD group. When someone joins or leaves a team in AD, their Cortex permissions update automatically.
&gt;
&gt; **Note:** The Import AD Group feature is only enabled when the Cloud Identity Engine (CIE) is connected and configured.

1. Select Settings → Configurations → Access Management → **User Groups**.
2. Click **Import AD Group**.
3.  In the **Role** tab, define the following parameters:

**Import AD Group**
- Description: Type to search the CIE in real time, and choose a group or Organizational Unit (OU) to import from Active Directory.
&gt; **Note:**
&gt; Only CSP and SSO users already existing in Cortex will be imported.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | Description        | Description of the imported user group.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
    | Role               | Select the group role associated with this user group. You can only have a single role designated per group.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
    | SAML Group Mapping | Maps the SAML group membership to this user group. For example, you have defined a `Cortex Admins` group. You need to name this group exactly how it appears in Okta.
You can add multiple groups by pressing enter after each name to build a list.
&gt; **Note:**
&gt; When using Microsoft Entra ID for SSO, the SAML group mapping needs to be provided using the group object ID (GUID) and not the group name.
If you have not set up SSO in your tenant, skip this field and add it later. After you have added it, follow the procedure relevant to your IdP. For example, see [Set up Okta as the identity using SAML 2.0](../set-up-authentication/set-up-okta-as-the-identity-provider-using-saml-2.0.md) .
 |
4. Click the **Scope** tab to configure granular scoping for the imported group. You can limit the data and content that users can access by configuring the **Assets**, **Cases and Issues**, and **Endpoints** options the same as detailed in the custom user group instructions.
5. Click **Import**.
6.  Cortex creates a new User Group of type **AD Group** and immediately fetches the current members in the background. An update appears in **Notifications** when the import is complete. Following the import, Cortex Data Security automatically runs periodic background syncs with the CIE to ensure the group's membership stays up to date.

    &gt; **Note:**
&gt; NoteIf an imported group is later deleted from your Active Directory, Cortex Data Security automatically deletes the corresponding user group at the next sync cycle.
