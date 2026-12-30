# Access control and authentication

Path: Cortex XSIAM Documentation > Insights & Tips - Cortex XSIAM > Data and platform administration > Access control and authentication
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/insights-and-tips-cortex-xsiam/data-and-platform-administration/access-control-and-authentication
Products: cortex-xsiam
Summary: Learn how Cortex XSIAM manages role-based and scope-based access, SAML single sign-on, session controls, and tenant isolation.
### Roles (RBAC)

Cortex XSIAM includes predefined roles for administration, investigation and response, and specialized functions (for example, Account Admin, Instance Administrator, Investigator, Responder, Security Admin, and Viewer). Copy a predefined role to create a custom role with least-privilege permissions. Some roles depend on licensed modules. See [Set up users, groups, and roles](../../onboard-cortex-xsiam/deployment-steps/set-up-users-and-roles.md).

### Cortex Agentic Assistant permissions

These permissions govern how you interact with and manage the artificial intelligence (AI) workforce in Cortex XSIAM. **Interact with Agents** lets you use assistants in chat, trigger agents, and access system or public agents. **Manage Actions** lets you view, create, update, delete, and register actions from scripts or commands. **Manage Agents** lets you manage your custom interactive AI assistants. **Agents Admin** provides full administrative control over system actions, system agents, and every agent in the organization.

> **Note:** AI agents in the Cortex Agentic Assistant never exceed the invoking user's permissions or scope.

### Scope-based access (SBAC)

Limit what each user, group, or API key can see, such as endpoints, assets, cases, and dataset rows, by tags, for example by region or business unit. SBAC is disabled by default. Assign scopes before you enable it. See [Manage user scope](../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-scope.md).

### Authentication

* **SSO with SAML 2.0:** Use your identity provider, such as Microsoft Entra ID or Okta, and map IdP groups to Cortex XSIAM user groups and roles. Enforce MFA and conditional access in the IdP. See [Authenticate users using SSO](../../onboard-cortex-xsiam/deployment-steps/set-up-authentication/authenticate-users-using-sso.md).
* **Directory groups:** Synchronize Active Directory groups to assign roles.

### Session and network restrictions

* Restrict console logins and API access to approved IP ranges.
* Set session expiration (1–24 hours) and inactivity logout.

See [Configure security settings](../../onboard-cortex-xsiam/post-deployment/configure-security-settings.md).

### Tenant isolation

Each tenant's data is logically isolated. To segregate business units completely, use separate child tenants managed from a main tenant. For customer-managed encryption keys, see [Data encryption BYOK](data-encryption-byok.md).
