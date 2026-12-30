# Cortex XSIAM onboarding checklist

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Deployment steps > Cortex XSIAM onboarding checklist
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/cortex-xsiam-onboarding-checklist
Products: cortex-xsiam, onboarding
Summary: Cortex XSIAM onboarding checklist for activation, data source configuration, XDR agent deployment, and analytics setup.
Use this Cortex XSIAM onboarding checklist to plan, deploy, and configure your security operations environment. Complete activation, data source configuration, Cortex XDR agent deployment, and analytics setup.

> **Warning:** This checklist does not include any specific Cloud Security requirements. If you have a Cortex XSIAM Premium license or another XSIAM license with Cloud Posture Security/Runtime, you should also onboard Cloud Posture Security and Runtime during or after completing this stage. For more information about Cloud Security onboarding, see [Cloud service provider (CSP) onboarding](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding.md).

### Cortex XSIAM deployment checklist

This deployment phase sets up Cortex XSIAM infrastructure, data pipelines, endpoint protection, and security analytics.

- 1. Activation and initial setup: ✅ In the Cortex Gateway, activate Cortex XSIAM and confirm license status.
✅ Enable access to required PANW resources and set up encryption keys (BYOK), if required.
✅ Assign initial administrator and analyst-type user roles (Responder/Investigator), create user groups, and assign roles to those groups (recommended) to a limited number of users initially. You can update this later.
✅ Set up access through the Customer Support Portal or SAML single sign-on. — [Activate Cortex XSIAM](activate-cortex-xsiam.md)[Enable access to required PANW resources](activate-cortex-xsiam/enable-access-to-required-panw-resources.md)[Set up users and roles](set-up-users-and-roles.md)[Set up authentication](set-up-authentication.md)
- 2. Configure content: Configure network security data, such as Palo Alto Networks Next-Generation Firewalls, and network devices.
- 2. Configure content: Configure identity and user data. Install the Cloud Identity Engine (optional and highly recommended), which provides the necessary Active Directory or Microsoft Entra ID/Okta context (user names, group membership, computer names) to map a raw event (for example, an IP address) to a user or asset.
- 2. Configure content: Connect cloud audit logs for the most critical providers, such as AWS CloudTrail, Azure Activity Logs, and Google Cloud Audit Logs, directly to Cortex XSIAM.
- 2. Configure content: Configure/enable a key Threat Intelligence feed, such as the Unit 42 Intelligence feed, to enrich incoming issues. This ensures that as soon as a log/alert hits the Data Lake, it has the latest malicious context.
- 3. Deploy the XDR agent: [Create an agent installation package](install-cortex-xdr-agents/create-an-agent-installation-package.md)
- 3. Deploy the XDR agent: [Set up endpoint profiles and exception rules](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules.md)
- 3. Deploy the XDR agent: [Set up agent settings profiles](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles.md)
- 3. Deploy the XDR agent: [Configure global agent settings](install-cortex-xdr-agents/configure-global-agent-settings.md)
- 4. Enable Analytics and Identity Analytics: ✅ Enable Cortex XSIAM Analytics engine (if not already enabled).
The analytics engine accesses your logs as they are streamed to Cortex XSIAM, including firewall data, and analyzes them as soon as they arrive.
> **Note:**
> You need EDR or network logs from at least 30 endpoints over a minimum of 2 weeks, or Cloud audit logs over a minimum of 2 weeks.
✅ Enable Identity Analytics, which focuses on user behavior that is critical since attackers primarily target credentials. It has two main functions:
- User/Entity Behavior Analytics (UEBA): Profiles users, hosts, and groups based on identity data and flags anomalies like a user logging in from a new country (Impossible Traveler), accessing an unusual database, or transferring a massive file volume outside of their norm.
- Investigation context: When an issue fires, Identity Analytics ensures that the relevant user profile details, recent activities, and group membership are automatically aggregated and displayed with a user-based Analytics type issue and Analytics BIOC rule &gt; **Note:** &gt; The Cloud Identity Engine must be set up.
✅ Enable the Identity Threat Detection and Response (ITDR) add-on (optional), which enhances the analytics baseline capabilities to include the Directory Infrastructure. This enables the detection of advanced attacks targeting Domain Controllers and other identity components.
In addition, the ITDR module integrates proactive capabilities by using attack surface management to identify and expose identity-related security flaws and vulnerabilities before they can be exploited.
 | - [Enable the Analytics Engine and Identity Analytics](cortex-xsiam-analytics/enable-the-analytics-engine-and-identity-analytics.md)
- [Identity Analytics](../../detect-investigate-and-respond-to-threats/threat-management/analytics/identity-analytics.md)
- [Identity Threat Detection and Response (ITDR)](../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr.md)
                                                                                                                                                                                                                                                               |

Your Cortex XSIAM is now operational and is collecting data.
