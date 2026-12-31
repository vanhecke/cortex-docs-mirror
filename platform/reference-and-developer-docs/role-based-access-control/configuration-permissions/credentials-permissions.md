# Credentials permissions
> Manage access to Cortex credentials and secure connection settings.
Applies to: XSIAM XDR AGENTIX
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/configuration-permissions/credentials-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/configuration-permissions/credentials-permissions, cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/configuration-permissions/credentials-permissions

[only XSIAM XDR]

Controls access to stored credential sets (reusable authentication objects that integrations and systems reference for connecting to external services). Credential sets centralize sensitive authentication data (such as, usernames, passwords, certificates, and API tokens) so they can be managed in one place rather than being embedded in each integration configuration.

[/only]

[only AGENTIX]

Controls access to stored credential sets (reusable authentication objects that integrations and systems reference for connecting to external services). Credential sets centralize sensitive authentication data (usernames, passwords, certificates) so they can be managed in one place rather than being embedded in each integration configuration.

[/only]

Users can access Credentials on the **Credentials** page by going to **Settings** → **Configurations** → **Integrations** → **Credentials**.

[only XSIAM XDR]

To view the **Credentials** page, users require the following **View** permissions:

* Integrations
* Data Sources
* External Issue Mapping

[/only]

[only AGENTIX]

**Note:**
To view the **Credentials** page, users require the following view permissions:

* Integrations
* Data Sources

[/only]

Without these permissions, users can't view the Credentials page.

For more information, see [Manage credentials](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/manage-credentials.md).

[only XSIAM XDR]

| Permission | Description | Role Example |
|---|---|---|
| None | Completely revokes access to stored secrets. The **Credentials** page is hidden from the UI, all related Public API endpoints are blocked, and users cannot view or reference stored credentials in integrations, scripts, or playbooks. | CLI Role, CLI Read Only Role |
| View | Enables backend API read access to credential sets (e.g., for automation or API-based workflows).
If users have access to the Credentials page, they can view a list of stored credential sets and their names. Users can't create, modify, or delete credential sets.
|

[/only]

[only AGENTIX]

| Permission | Description | Role Example |
|---|---|---|
| View | Enables backend API read access to credential sets (e.g., for automation or API-based workflows).
If users have access to the **Credentials** page, they can view a list of stored credential sets and their names. Users can't create, modify, or delete credential sets.
|

[/only]

- SOC Tier-1, 2, and 3 Analysts: May need to verify credential status/credential configurations.

- Threat Hunter: Verify integration authentication.

|
| View/Edit | If users have access to the Credentials page, they can manage credential sets, including creating, deleting, and editing credentials. | Security Engineer: Manage integration credentials. |

#### Required and recommended permissions

Credentials often serve as dependencies for other automation and integration tasks. Consider adding these permissions:

| Permission | Permission Level | Reason |
|---|---|---|
| Integrations | View or View/Edit |

- View: Core permission to access the Credentials page. Required.

- View/Edit: Highly Recommended. Users who manage credentials typically also need to configure integration instances that reference those credentials.

[only XSIAM XDR]

|
| Data Sources | View | View: Core permission to access the Credentials page. Required. |
| External Issue Mapping | View | View: Core permission to access the Credentials page. Required. |
| Playbooks | Enabled | Strongly recommended to view integrations that use the stored credentials. |
| Scripts | Enabled | Strongly recommended to view scripts that may use credentials for external API calls. |
| Marketplace | View | Recommended. Allows browsing and installing integration content packs from the Marketplace, which may include integrations that use credential sets. |
| Audit | View | Recommended to track credential creation, modification, and usage for security compliance. |

[/only]

[only AGENTIX]

|
| Data Sources | View | View: Core permission to access the **Credentials** page. Required. |
| Playbooks | Enabled | Strongly recommended to view integrations that use the stored credentials. |
| Scripts | Enabled | Strongly recommended to view scripts that may use credentials for external API calls. |
| Marketplace | View | Recommended. Allows browsing and installing integration content packs from the Marketplace, which may include integrations that use credential sets. |
| Audit | View | Recommended to track credential creation, modification, and usage for security compliance. |

[/only]
