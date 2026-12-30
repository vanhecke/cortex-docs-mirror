# Access control and authentication

Path: Cortex AgentiX Documentation > Insights & tips - Cortex AgentiX > Access control and authentication
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/insights-and-tips-cortex-agentix/access-control-and-authentication
Products: cortex-agentix
Summary: Configure Cortex AgentiX role-based access, scope controls, SAML SSO, and tenant security restrictions.
### Roles (RBAC)

Cortex AgentiX includes predefined roles for administration, investigation, and response, and specialized functions (for example, Account Admin, Instance Administrator, and Viewer). Copy a predefined role to create a custom role with least-privilege permissions. Some roles depend on licensed modules. See [Set up users, groups, and roles](../onboard-cortex-agentix/post-deployment-steps/set-up-users-and-roles.md).

### Cortex Agentic Assistant permissions [](#cortex-agentic-assistant-permissions)

These permissions govern how you interact with and manage the artificial intelligence (AI) workforce in Cortex XSIAM. **Interact with Agents** lets you use assistants in chat, trigger agents, and access system or public agents. **Manage Actions** lets you view, create, update, delete, and register actions from scripts or commands. **Manage Agents** lets you manage your custom interactive AI assistants. **Agents Admin** provides full administrative control over system actions, system agents, and every agent in the organization.

> **Note:** AI agents in the Cortex Agentic Assistant never exceed the invoking user's permissions or scope.

### Scope-based access (SBAC)

Limit what each user, group, or API key can see, such as assets, cases, and dataset rows, by tags (for example, region or business unit). SBAC is disabled by default. Assign scopes before you enable it. See [Manage user scope](../configure-cortex-agentix/users-and-roles-management/user-management/manage-user-scope.md).

### Authentication

* **SSO with SAML 2.0:** Use your identity provider, such as Microsoft Entra ID or Okta, and map IdP groups to Cortex AgentiX user groups and roles. Enforce MFA and conditional access in the IdP. See [Authenticate users using SSO](../configure-cortex-agentix/users-and-roles-management/set-up-authentication/authenticate-users-using-sso.md).
* **Directory groups:** Synchronize Active Directory groups to assign roles.

### Session and network restrictions

* Restrict console logins and API access to approved IP ranges.
* Set session expiration (1–24 hours) and inactivity logout.

See [Configure security settings](../onboard-cortex-agentix/post-deployment-steps/configure-security-settings.md).
