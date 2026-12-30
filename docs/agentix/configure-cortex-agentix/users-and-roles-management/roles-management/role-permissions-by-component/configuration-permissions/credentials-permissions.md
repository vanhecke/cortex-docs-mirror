# Credentials permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Configuration permissions > Credentials permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/configuration-permissions/credentials-permissions
Products: cortex-agentix
Summary: Control access to Cortex AgentiX credentials for integrations and automation.
Controls access to stored credential sets (reusable authentication objects that integrations and systems reference for connecting to external services). Credential sets centralize sensitive authentication data (usernames, passwords, certificates) so they can be managed in one place rather than being embedded in each integration configuration.

Users can access Credentials on the **Credentials** page by going to **Settings** → **Configurations** → **Integrations** → **Credentials**.

> **Note:** ### Note
>
> **Note:** To view the **Credentials** page, users require the following view permissions:
>
> **Note:** * Integrations
> * Data Sources
>
> **Note:** Without these permissions, users can't view the Credentials page.

For more information, see [Manage credentials](../../../../cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/integrations/manage-credentials.md).

- View: SOC Tier-1, 2, and 3 Analysts: May need to verify credential status/credential configurations.
- View: Threat Hunter: Verify integration authentication.
- View/Edit: If users have access to the **Credentials** page, they can manage credential sets, including creating, deleting, and editing credentials. — Security Engineer: Manage integration credentials.

**Required and recommended permissions**

Credentials often serve as dependencies for other automation and integration tasks. Consider adding these permissions:

- Integrations: View: Core permission to access the **Credentials** page. Required.
- Integrations: View/Edit: Highly Recommended. Users who manage credentials typically also need to configure integration instances that reference those credentials.
- Data Sources: View — View: Core permission to access the **Credentials** page. Required.
- Playbooks: Enabled — Strongly recommended to view integrations that use the stored credentials.
- Scripts: Enabled — Strongly recommended to view scripts that may use credentials for external API calls.
- Marketplace: View — Recommended. Allows browsing and installing integration content packs from the Marketplace, which may include integrations that use credential sets.
- Audit: View — Recommended to track credential creation, modification, and usage for security compliance.
