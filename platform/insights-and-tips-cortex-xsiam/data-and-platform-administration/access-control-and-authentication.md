# Access control and authentication
> Learn how Cortex manages role-based and scope-based access, SAML single sign-on, session controls, and tenant isolation.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/insights-and-tips-cortex-xsiam/data-and-platform-administration/access-control-and-authentication, cortex-xdr/insights-and-tips-cortex-xdr/data-and-platform-administration/access-control-and-authentication, cortex-cloud-posture-management/insights-and-tips-cortex-cloud/data-and-platform-administration/access-control-and-authentication, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/data-and-platform-administration/access-control-and-authentication, cortex-agentix/insights-and-tips-cortex-agentix/access-control-and-authentication

### Roles (RBAC)

[only XSIAM CLOUD-PM CLOUD-RT]

Cortex includes predefined roles for administration, investigation and response, and specialized functions (for example, Account Admin, Instance Administrator, Investigator, Responder, Security Admin, and Viewer). Copy a predefined role to create a custom role with least-privilege permissions. Some roles depend on licensed modules. See [Set up users, groups, and roles](../../onboard-cortex-xsiam/deployment-steps/set-up-users-and-roles.md).

[/only]

[only AGENTIX]

Cortex AgentiX includes predefined roles for administration, investigation, and response, and specialized functions (for example, Account Admin, Instance Administrator, and Viewer). Copy a predefined role to create a custom role with least-privilege permissions. Some roles depend on licensed modules. See [Set up users, groups, and roles](../../onboard-cortex-agentix/post-deployment-steps/set-up-users-and-roles.md).

[/only]

[only XSIAM AGENTIX]

### Cortex Agentic Assistant permissions

These permissions govern how you interact with and manage the artificial intelligence (AI) workforce in Cortex. **Interact with Agents** lets you use assistants in chat, trigger agents, and access system or public agents. **Manage Actions** lets you view, create, update, delete, and register actions from scripts or commands. **Manage Agents** lets you manage your custom interactive AI assistants. **Agents Admin** provides full administrative control over system actions, system agents, and every agent in the organization.

**Note:**
AI agents in the Cortex Agentic Assistant never exceed the invoking user's permissions or scope.

[/only]

[only XDR]

Cortex XDR includes predefined roles for administration, investigation and response, and specialized functions (for example, Account Admin, Instance Administrator, Investigator, Responder, Security Admin, and Viewer). Copy a predefined role to create a custom role with least-privilege permissions. Some roles depend on licensed modules. See Set up users, groups, and roles.

[/only]

### Scope-based access (SBAC)

[only XSIAM CLOUD-PM CLOUD-RT]

Limit what each user, group, or API key can see, such as endpoints, assets, cases, and dataset rows, by tags, for example by region or business unit. SBAC is disabled by default. Assign scopes before you enable it. See [Manage user scope](../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-scope.md).

[/only]

[only XDR]

Limit what each user, group, or API key can see, such as endpoints, assets, cases, and dataset rows, by tags, for example by region or business unit. SBAC is disabled by default. Assign scopes before you enable it. See Manage user scope.

[/only]

[only AGENTIX]

Limit what each user, group, or API key can see, such as assets, cases, and dataset rows, by tags (for example, region or business unit). SBAC is disabled by default. Assign scopes before you enable it. See [Manage user scope](../../configure-cortex-agentix/users-and-roles-management/user-management/manage-user-scope.md).

[/only]

### Authentication

[only XSIAM CLOUD-PM CLOUD-RT AGENTIX]

* **SSO with SAML 2.0:** Use your identity provider, such as Microsoft Entra ID or Okta, and map IdP groups to Cortex user groups and roles. Enforce MFA and conditional access in the IdP. See [Authenticate users using SSO](../../onboard-cortex-xsiam/deployment-steps/set-up-authentication/authenticate-users-using-sso.md).
* **Directory groups:** Synchronize Active Directory groups to assign roles.

[/only]

[only XDR]

* **SSO with SAML 2.0:** Use your identity provider, such as Microsoft Entra ID or Okta, and map IdP groups to Cortex XDR user groups and roles. Enforce MFA and conditional access in the IdP. See Authenticate users using SSO.
* **Directory groups:** Synchronize Active Directory groups to assign roles.

[/only]

### Session and network restrictions

* Restrict console logins and API access to approved IP ranges.
* Set session expiration (1–24 hours) and inactivity logout.

[only XSIAM CLOUD-PM CLOUD-RT AGENTIX]

See [Configure security settings](../../onboard-cortex-xsiam/post-deployment/configure-security-settings.md).

[/only]

[only XDR]

See Configure security settings.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Tenant isolation

[/only]

[only XSIAM]

Each tenant's data is logically isolated. To segregate business units completely, use separate child tenants managed from a main tenant. For customer-managed encryption keys, see [Data encryption BYOK](data-encryption-byok.md).

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Each tenant's data is logically isolated. To segregate business units completely, use separate child tenants managed from a main tenant.

[/only]
