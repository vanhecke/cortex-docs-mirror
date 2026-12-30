# Access control and authentication

Path: Cortex Cloud Posture Management > Insights & tips - Cortex Cloud > Data and platform administration > Access control and authentication
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/insights-and-tips-cortex-cloud/data-and-platform-administration/access-control-and-authentication
Products: cortex-cloud-posture, cortex-cloud
Summary: Learn how to manage role-based and scope-based access, SAML single sign-on, session controls, and tenant isolation in Cortex Cloud Posture Management.
### Roles (RBAC)

Cortex Cloud includes predefined roles for administration, investigation and response, and specialized functions (for example, Account Admin, Instance Administrator, Investigator, Responder, Security Admin, and Viewer). Copy a predefined role to create a custom role with least-privilege permissions. Some roles depend on licensed modules. See [Set up users, groups, and roles](../../onboard-and-configure/deployment-steps-and-checklist/set-up-users-and-roles.md).

### Scope-based access (SBAC)

Limit what each user, group, or API key can see, such as endpoints, assets, cases, and dataset rows, by tags, for example by region or business unit. SBAC is disabled by default. Assign scopes before you enable it. See [Manage user scope](../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

### Authentication

* **SSO with SAML 2.0:** Use your identity provider, such as Microsoft Entra ID or Okta, and map IdP groups to Cortex Cloud user groups and roles. Enforce MFA and conditional access in the IdP. See [Authenticate users using SSO](../../onboard-and-configure/deployment-steps-and-checklist/set-up-authentication/authenticate-users-using-sso.md).
* **Directory groups:** Synchronize Active Directory groups to assign roles.

### Session and network restrictions

* Restrict console logins and API access to approved IP ranges.
* Set session expiration (1–24 hours) and inactivity logout.

See [Configure security settings](../../onboard-and-configure/post-deployment-steps/set-up-your-environment/configure-security-settings.md).

### Tenant isolation

Each tenant's data is logically isolated. To segregate business units completely, use separate child tenants managed from a main tenant.
