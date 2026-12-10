---
description: >-
  Get started with Cortex XSIAM Identity Threat Detection and Response to
  protect identities and investigate threats.
tags:
  - cortex-xsiam
---

# Get started with ITDR

Identity Threat Detection and Response (ITDR) is an add-on license. You can add it to Cortex XDR Pro, Cortex XSIAM (all tiers, including NG SIEM), Cortex Cloud Runtime Security, and Cortex Data Security. Before you set up ITDR, check which capabilities and identity data sources your license supports.

## ITDR availability by license

{% hint style="info" %}
### Prerequisites

ITDR requires the Analytics engine and Identity Analytics to be enabled. Identity Analytics is enabled automatically when you activate the ITDR add-on. For more information, see [Enable the Analytics engine and Identity Analytics](../../onboard-cortex-xsiam/deployment-steps/cortex-xsiam-analytics/enable-the-analytics-engine-and-identity-analytics).
{% endhint %}

### ITDR capabilities

After the ITDR add-on is activated, these capabilities work the same way with every license that supports it.

| Capability                                                                                                                                                       | Cortex XDR Pro + ITDR | Cortex XSIAM + ITDR                          | Cortex Cloud Runtime Security + ITDR |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | -------------------------------------------- | ------------------------------------ |
| ITDR analytics detectors (compromised accounts, insider threats)                                                                                                 | Enabled               | Enabled                                      | Enabled                              |
| User risk score, User Risk view                                                                                                                                  | Enabled               | Enabled                                      | Enabled                              |
| User 360 view: SaaS activity, roles, peer groups, and activity hours                                                                                             | Enabled               | Enabled                                      | Enabled                              |
| Asset roles configuration and the `getrole` XQL stage                                                                                                            | Enabled               | Enabled                                      | Enabled                              |
| Identity profiles: Conditional Access, LDAP Protection, AD-SPM, Weak Password widget and column on identity assets (Cortex XDR agent 9.1 or later, Windows only) | Enabled               | Enabled (NG SIEM requires Cortex XDR agents) | Enabled                              |

{% hint style="info" %}
The Cortex XSIAM Advanced SOC add-on includes ITDR.
{% endhint %}

### Identity data sources

What changes between licenses is how you bring identity and SaaS data into your tenant.

| Data source                                                                                            | Cortex XDR Pro + ITDR                                       | Cortex XSIAM + ITDR                                                | Cortex Cloud Runtime Security + ITDR                     |
| ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------- |
| Cortex XDR agent (endpoint authentication, LDAP events)                                                | Enabled                                                     | Enabled                                                            | Enabled                                                  |
| Active Directory and Microsoft Entra ID directory data through the Cloud Identity Engine               | Enabled                                                     | Enabled                                                            | Enabled                                                  |
| Identity-provider collectors: Okta, Microsoft Entra ID (Azure AD), PingOne, OneLogin, Google Workspace | Enabled\*                                                   | Enabled                                                            | Enabled with Data Collection add-on                      |
| SaaS data collectors: Microsoft 365, Salesforce, Workday, ServiceNow, Box, Dropbox                     | Enabled with the Cortex Cloud Posture Management license \* | Enabled with licenses that include Cortex Cloud Posture Management | Enabled with Data Collection add-on                      |
| HTTP log event collector (custom or unsupported sources)                                               | Enabled                                                     | Enabled                                                            | Enabled with Data Collection add-on                      |
| Broker VM Syslog and Windows Event Collector applets                                                   | Enabled                                                     | Enabled                                                            | Enabled with Data Collection add-on                      |
| Marketplace integrations and event collectors, such as GitLab, GitHub, and Duo                         | Not supported                                               | Enabled                                                            | Not supported (you can use the HTTP log event collector) |

\* Newer Cortex XDR tenants that don't have a GB-based data ingestion license might see fewer collectors. For details, see [Cortex XDR license plans](https://app.gitbook.com/s/cyIgISZgANJYkmLlnwdK/learn-about-cortex-xdr/cortex-xdr-license-plan).

{% hint style="warning" %}
### Third-party data counts toward your ingestion license

Third-party logs from identity providers and SaaS apps count toward your daily GB ingestion license.
{% endhint %}

### Onboarding GitLab and other marketplace sources with Cortex XDR Pro

Cortex XDR Pro doesn't support marketplace integrations, so the GitLab Event Collector isn't available on Cortex XDR Pro. To bring GitLab audit events into Cortex XDR Pro, send them to an HTTP log event collector. Data ingested this way is searchable with XQL and can be used in correlation rules. ITDR analytics detectors are optimized for data from Cortex XDR agents and the identity-provider collectors listed above.

### Human identities and SaaS identity inventory

ITDR analyzes identity activity from the sources above. A unified inventory of human identities across your SaaS apps, which correlates accounts, permissions, and posture for each person, requires a Cortex Cloud Posture Management license (SaaS Security Posture). For details, see [Cortex Cloud Identity Security functionality](../../cloud-security/cortex-cloud-identity-security/cortex-cloud-identity-security-functionality).

| Goal                                                                           | Licenses that support it                                                                                                 |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Detect identity threats on endpoints, Active Directory, and identity providers | Any of the following, each with the ITDR add-on: Cortex XDR Pro, Cortex XSIAM (all tiers), Cortex Cloud Runtime Security |
| Onboard marketplace sources, such as GitLab                                    | Cortex XSIAM (all tiers) with the ITDR add-on. Cortex XDR Pro doesn't support marketplace integrations.                  |
| Build a SaaS human-identity inventory with posture                             | Cortex Cloud Posture Management or Cortex Cloud Runtime Security                                                         |

## Set up ITDR

To deploy and configure the Identity Threat Detection and Response module features, follow the steps below.

1. Activate the ITDR add-on license from **Settings → Cortex XSIAM License**. This automatically enables Identity Analytics. To confirm, go to **Settings → Configurations → Analytics**.
2. Activate and onboard the [Cloud Identity Engine](https://docs.paloaltonetworks.com/identity/activation-and-onboarding/get-started-with-the-cloud-identity-engine).
3. Set up the dedicated Identity permissions and roles in **Settings → Configurations → Access Management → Roles → Identity Security**. For more information, see [RBAC in ITDR](manage-role-based-access-control-rbac-in-itdr).
4. Set up the [CyberArk ISP integration](https://xsoar.pan.dev/docs/reference/integrations/cyber-ark-isp) which collects the audit events for the analytics detectors.
5. For identity insights, alerts, policies, or group hierarchies specific to cloud infrastructure platforms such as AWS, GCP, or Azure, onboard these cloud providers in **Settings → Configurations → Data Collection → Data Sources & Integrations**.
6. [Configure Identity Profiles](#set-up-identity-profiles) to unify AD-SPM, Conditional Access, and LDAP Protection controls in one centralized hub.
7. Onboard your identity data sources. Use the [Identity data sources](#identity-data-sources) table to choose the right method for your license.

## Set up Identity Profiles

The Identity Profile centralizes identity security policies for Domain Controllers. It supports consistent security controls across your environment. After configuration, the profile must be mapped to policies for Domain Controller endpoints.

{% hint style="info" %}
### Note

Identity Profile requires Cortex XSIAM 3.5, Cortex XDR 5.1, or Cortex Cloud Runtime 2.1 or later. It also requires Cortex XDR agent 9.1 or later. It is unavailable for Cortex XSIAM 2.x and Cortex XDR 3.x tenants.

Conditional Access Policy (CAP) requires agent version 9.3 or later, and takes effect after agent restart.\
Active Directory Security Posture Management (AD-SPM) requires agent version 9.3 or later.

Policies can contain an Identity Profile in mixed-agent environments. Agents earlier than version 9.1 ignore these settings.

Identity Profile is available in Windows endpoints.
{% endhint %}

To customize settings for specific agents, create an Identity Profile and assign it to policy rules for Domain Controller endpoints.

1. Add a profile and define its basic settings.
   1.  Go to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Select **+ Add Profile**, then select whether to create or import a profile.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>Imported profiles are added. They do not replace existing profiles.</p></div>
   2. Select the **Windows** platform and **Identity** profile type.
   3. Click **Next**.
   4. Enter a unique **Profile Name**. Use only letters, numbers, or spaces. Names must contain 30 characters or fewer.
   5. Add a **Description** with the profile's purpose or business reason. For example, include a case ID or help desk ticket link.
2.  Use the toggle to enable or disable **AD-SPM**.\
    Use **Active Directory Security Posture Management** to monitor Active Directory for risky account configurations, weak or compromised passwords, unused accounts, and excessive privileges.

    When enabled, both **Weak Password** detection and **AD-SPM** are enabled.
3.  Use the toggle to enable or disable **Conditional Access**. When enabled, configure these options:

    | Item                           | Options                       | More details                                                                                                                                                                                                                           |
    | ------------------------------ | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Silent Logging Mode            | `On` `Off`                    | When set to **On**, you can observe the impact of this profile before enforcing policies.                                                                                                                                              |
    | Service Availability Fail-Mode | `Allow Access` `Block Access` | Defines global system behavior when the entire Conditional Access service is unavailable and rule evaluation is impossible. **Allow Access** minimizes disruption and helps prevent user lockout. **Block Access** maximizes security. |
    | Conditional Access Policy      | —                             | Open the **Identity Access Rules** page to view or change current Conditional Access policies.                                                                                                                                         |
4.  Configure **LDAP Protection** to analyze and act on suspicious LDAP queries sent to Domain Controllers. This feature detects and blocks Active Directory reconnaissance attacks. Use the toggle to enable or disable it.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>LDAP Protection takes effect after an agent restart.</p></div>

    | Item                                              | Options                 | More details                                                                                                     |
    | ------------------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------- |
    | Action Mode                                       | Block, Report, Disabled | The Cortex XDR agent performs this action when it detects suspicious Domain Controller queries.                  |
    | Monitor and Collect Domain Controller LDAP Events | Enabled, Disabled       | When enabled, the agent collects LDAP query information and creates events for investigating suspicious queries. |
5. Click **Create** to save the profile.

### What to do next

Apply the new profile by adding it to a policy rule. You can also define other profiles first. Policy rules let you select the endpoints that receive the policy.
