# SaaS Identity Security

Path: Cortex XSIAM Documentation > Cloud Security > Cloud SaaS Security > SaaS Identity Security
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/cortex-cloud-saas-security/saas-identity-security
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/saas-security/saas-security/saas-identity-security
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/saas-security/saas-security/saas-identity-security
Applies to: Cortex XSIAM, Cortex Cloud
Summary: SaaS Identity Security in Cortex XSIAM

SaaS Identity brings visibility, posture, risk analysis, effective permissions, and compliance controls to SaaS identities. It unifies the human and non-human identities across your connected SaaS applications into a single inventory. It resolves the effective permissions behind groups and role assignments, so you can see who has access to what. Identities are evaluated for risky setups such as weak authentication, insecure permissions, and excessive access, with findings raised as issues and cases.

### Discovery and inventory

SaaS Identity discovers identities across your connected SaaS applications, ingesting user profiles, service accounts, external users, roles, groups, and secrets. Each provider's identities are normalized into a common format and written into the Unified Asset Inventory (UAI), where they are regularly refreshed. The result is visibility into your SaaS identity landscape, helping eliminate blind spots from unmanaged or orphaned identities.

Discovered identities fall into four types, so that equivalent entities from different providers can be compared and queried the same way:

* **Human identities**: The accounts people use to sign in to each SaaS application. A person usually has a separate account in each application, and the Unified Identities view in Identity Security links them together. An account can be local to the application or federated through your identity provider. Each account records attributes such as email, username, status, and MFA enrollment.
* **Non-human identities**: Accounts and credentials used by applications and automated processes rather than people, including third-party integrations such as OAuth marketplace add-ons. They include:
  * **Service accounts**: Machine accounts such as service principals, bots, and app integrations. Third-party integrations appear here, unless they're represented only by a key or token. A service account stays the same identity even when its credentials are rotated.
  * **Secrets**: API keys, API tokens, access keys, and other vendor-issued tokens. Integrations represented only by a key or token appear here. Each secret is its own asset. A secret's access may come from its owner, or from roles and memberships granted to the secret itself.
* **Groups**: Collections of human and non-human identities, such as teams and user groups. A group holds members and can be granted roles and policies that its members inherit. Groups can be nested inside other groups.
* **Policies**: The objects a SaaS platform uses to grant access, such as roles, profiles, permission sets, and permission set groups. They give access to identities rather than holding it themselves.

You can see these assets in **Modules > SaaS Security > Asset Inventory > Identity Assets**, or in the **Modules > Identity Security > Identity Assets Inventory** pages under the **SaaS** tab. Click an asset to open its asset card, which shows its properties, a summary of its active issues and cases, highlights, and its access and relationships. Because identities are written to UAI, they also appear in the platform-wide asset inventory and are queryable in XQL alongside all other asset classes.

### Effective permissions

For Google Workspace, SaaS Identity calculates effective permissions, meaning what an identity can actually reach rather than only what it was directly granted. It combines direct assignments, group and role memberships, and inherited access into a graph of identities, groups, roles, and permissions. Nested groups are resolved down to individual accounts, so each identity is assessed on its true privilege level. Effective permissions are regularly refreshed, and are available from the identity's asset card.

### Data Access

For SaaS applications scanned by Cortex Data Security, you can also see access from the data side. When you view a file, folder, or drive in Data Security, you can see the identities that have access to it and the level of access each holds.

### Risks and issues

SaaS Security detects identity-related risks so that weak authentication, stale credentials, and excessive access can be fixed before they lead to compromise. Together with effective permissions, these findings help you enforce the principle of least privilege.

Findings flag dormant human and non-human accounts, credentials that haven't been rotated or are about to expire, overprivileged accounts with administrative or elevated permissions, guest and external user accounts, local accounts that bypass your identity provider or single sign-on, and active users without MFA.

Identities are also tagged with insights, such as administrative access, external, inactive, and excessive permissions. These appear on asset cards and as inventory filters, so you can investigate exposure that hasn't raised an issue.

Findings are raised as issues and cases in the standard Cortex workflow, where they can be triaged, investigated, and tracked alongside findings from other sources — so identity risk is prioritized against everything else competing for attention, rather than in a console of its own. They appear on the SaaS Security overview, on the **Issues** and **Cases** pages, and in the issues summary on each asset card.

### Compliance

Identity-related settings are also evaluated at the account level. SaaS Security Checks assesses tenant-wide configuration — including identity and access settings such as MFA enforcement and password policy — against industry frameworks. Results are viewable per account under **Modules > SaaS Security > Asset Inventory > Provider Instances**, or mapped to frameworks in the Compliance Center under **Posture Management > Compliance**.
