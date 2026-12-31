# Identity analytics and ITDR
> Learn how Cortex Identity Analytics and ITDR detect identity threats and assess user risk.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/insights-and-tips-cortex-xsiam/detection-engineering-and-threat-intelligence/identity-analytics-and-itdr, cortex-xdr/insights-and-tips-cortex-xdr/detection-engineering-and-threat-intelligence/identity-analytics-and-itdr, cortex-cloud-posture-management/insights-and-tips-cortex-cloud/detection-engineering-and-threat-intelligence/identity-analytics-and-itdr, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/detection-engineering-and-threat-intelligence/identity-analytics-and-itdr

Cortex provides user and entity behavior analytics (UEBA) at two levels.

| | Identity Analytics | ITDR add-on |
|---|---|---|
| Availability | Included; enable it in Analytics settings | Add-on license |
| Focus | Profiles users and flags anomalous behavior in analytics issues | Identity threat detection, risk management, and identity posture |
| User context | User profile, Active Directory groups, logins, hosts, and issues in the analytics view | **User Risk View**, **Risk Management dashboard**, and automated **Asset Roles** |
| Additional capabilities | — | Identity detection rules, Active Directory Security Posture Management (AD-SPM), Conditional Access Policy, LDAP protection, and response and remediation content |

### Enable Identity Analytics

1. Set up the Cloud Identity Engine.
2. Activate Analytics.
3. In **Settings** → **Configurations** → **Analytics**, enable **Identity Analytics**.

[only XSIAM]

See [Identity Analytics](../../detect-investigate-and-respond-to-threats/threat-management/analytics/identity-analytics.md) and [Enable the Analytics Engine and Identity Analytics](../../onboard-cortex-xsiam/deployment-steps/cortex-xsiam-analytics/enable-the-analytics-engine-and-identity-analytics.md).

[/only]

[only XDR]

See Identity Analytics and Enable the Analytics Engine and Identity Analytics.

[/only]

[only CLOUD-PM]

Enable the Analytics Engine and Identity Analytics to use these detections.

[/only]

[only CLOUD-RT]

See [Identity Analytics](../../detect-investigate-and-respond-to-threats/threat-management/analytics/identity-analytics.md) and Enable the Analytics Engine and Identity Analytics.

[/only]

### ITDR

[only XSIAM CLOUD-RT]

See [Identity Threat Detection and Response (ITDR)](../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr.md).

[/only]

[only XSIAM]

**Note:**
Use Autonomous playbooks for ITDR, Active Directory, and SSO Cortex Analytics issues.

[/only]

[only XDR]

See Identity Threat Detection and Response (ITDR).

[/only]

[only CLOUD-PM]

For information about identity security capabilities, see [Identity assets](../../detect-investigate-and-respond-to-threats/asset-management/asset-classes/identity-assets.md).

[/only]

### Data sources

Identity analytics uses data from identity providers (such as Microsoft Entra ID, Okta, and Ping Identity), Active Directory, endpoints, and network logs. Third-party UEBA alerts can also be ingested through integrations.
