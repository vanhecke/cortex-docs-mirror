# Identity Security permissions
> Configure Identity Security permissions in Cortex.
Applies to: XSIAM XDR
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/identity-security-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/identity-security-permissions

Identity Security provides centralized visibility and governance over human and non-human identities across cloud, SaaS, and on-premises environments. Users access these features by going to **Modules** → **Identity Security**.

Identity Security has two parts, each with its own permissions and license:

[only XSIAM]

* **Cloud Identity Security (posture):** Detects misconfigured IAM policies, over-privileged accounts, inactive identities, and excessive permissions. Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license. For more information, see [Cloud Identity Security](../../cloud-security/cortex-cloud-identity-security.md).
* **Identity Threat Detection and Response (ITDR):** Detects active attacks such as compromised credentials, privilege escalation, lateral movement, and suspicious authentication patterns. Requires the ITDR add-on. For more information, see [Identity Threat Detection and Response (ITDR)](../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr.md).

[/only]

[only XDR]

* **Cloud Identity Security (posture):** Detects misconfigured IAM policies, over-privileged accounts, inactive identities, and excessive permissions. Requires a Cloud Posture Security or Cloud Runtime Security license. For more information, see [Cloud Identity Security](../../cortex-cloud-identity-security/what-is-cortex-cloud-identity-security.md).
* **Identity Threat Detection and Response (ITDR):** Detects active attacks such as compromised credentials, privilege escalation, lateral movement, and suspicious authentication patterns. Requires the ITDR add-on. For more information, see [Identity Threat Detection and Response (ITDR)](../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr.md).

[/only]

| Permission | Permission applies to | What it controls in Cortex |
|---|---|---|
| Identity Security | Cloud Identity Security | Identity Asset Inventory, identity access analysis (the **Identity** tab and **Review Unused Permissions** on an identity asset), and posture identity issues |
| [Identity Security Dashboard](identity-security-permissions/identity-security-dashboard-permissions.md) | Cloud Identity Security | Data in the **Overview** dashboard widgets |
| [Correlation Rules](identity-security-permissions/correlation-rules-permissions.md) | Cloud Identity Security | **Settings** → **Configurations** → **Identity Configuration** → **Correlation Rules** |
| [Trusted Entities](configuration-permissions/trusted-entities-permissions.md) | Cloud Identity Security | **Settings** → **Configurations** → **Identity Configuration** → **Trusted Entities**. To configure the Trusted Entities permission, see [Trusted Entities permissions](configuration-permissions/trusted-entities-permissions.md). |
| [Identity Security Runtime](identity-security-permissions/identity-security-runtime-permissions.md) | ITDR | **Issues** → **Threats**, **Detection Rules** → **Threats**, the User Risk View, and **Risk Scores** → **User Scores** |
| [Conditional Access Policy](identity-security-permissions/conditional-access-policy-permissions.md) | ITDR | **Conditional Access Policies** → **Rules** and **Logs**, and Conditional Access in identity profiles |

## Identity Security

[only XSIAM]

**Applies to:** Cloud Identity Security only. Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

[/only]

[only XDR]

**Applies to:** Cloud Identity Security only. Requires a Cloud Posture Security or Cloud Runtime Security license.

[/only]

**What it controls in Cortex:**

* **Identity inventory:** **Modules** → **Identity Security** → **Identity Asset Inventory**, with the **All Identity Assets**, **Human Identities**, **Non-Human Identities**, **Groups**, and **Policies** pages. For more information, see [Cloud Identity Security functionality](../../cloud-security/cortex-cloud-identity-security/cortex-cloud-identity-security-functionality.md) and [Unified Human Identities](../../cloud-security/cortex-cloud-identity-security/unified-human-identities.md).
* **Identity access analysis:** When you open an identity asset from the inventory:
  * The **Identity** tab shows the access graph and the simple and advanced access tables. For more information, see [Explore permissions using the simple and advanced access tables](../../cloud-security/cortex-cloud-identity-security/explore-permissions-using-the-simple-and-advanced-access-tables.md) and [How does Effective Permission Calculation work?](../../cloud-security/cortex-cloud-identity-security/how-does-effective-permission-calculation-work.md).
  * The **Overview** tab includes **Review Unused Permissions**, which recommends permissions to remove and generates least-privilege policies. For more information, see [Achieve the principle of least privilege access](../../cloud-security/cortex-cloud-identity-security/achieve-the-principle-of-least-privilege-access.md).
* **Identity issues:** **Modules** → **Identity Security** → **Issues** → **Posture**, together with **View** for [Cases & Issues](cases-and-issues-permissions.md). For more information, see [Review and improve your Identity Security posture](../../cloud-security/cortex-cloud-identity-security/review-and-improve-your-identity-security-posture.md).
* **Identity posture rules and the dashboard:** Opening **Modules** → **Identity Security** → **Detection Rules** → **Posture** and **Modules** → **Identity Security** → **Overview** also require this permission. Each needs other permissions too. See Required and recommended permissions.

| Permission | Description | Roles Example |
|---|---|---|
| None | Users can't access these pages, and they're hidden from the navigation:

- **Modules** → **Identity Security** → **Identity Asset Inventory** (**All Identity Assets**, **Human Identities**, **Non-Human Identities**, **Groups**, and **Policies**)

- **Modules** → **Identity Security** → **Issues** → **Posture**

- **Modules** → **Identity Security** → **Detection Rules** → **Posture**

- **Modules** → **Identity Security** → **Overview**

Users also can't view the **Identity** tab or **Review Unused Permissions** on an identity asset.
| Users who don't work with identities. |
| View | Read-only access to the identity inventory, identity access analysis, and posture identity issues. Users can investigate identity data, but can't make changes. |

- SOC Tier-1 Analyst: View identity posture issues during triage.

- SOC Tier-2 Analyst and Threat Hunter: Investigate identities and their permissions.

|
| View/Edit | All View capabilities, plus making changes on the identity inventory, identity access analysis, and posture identity issues pages. | Security Engineer: Manage Cloud Identity Security, combined with the permissions listed here. |

## Required and recommended permissions

To effectively secure identities and investigate identity-based threats, analysts and engineers need visibility into the underlying cloud configurations, automation responses, and compliance standards. Consider adding the following permissions:

| Permission | Permission Level | Reason |
|---|---|---|
| Cases & Issues | View | Required. Needed to see the cases and issues generated by identity detection rules. |
| Cloud Security Permissions | View or View/Edit |

- View: Required. Needed to open **Detection Rules** → **Posture** and the Top Posture Issues widget.

[only XSIAM]

- View/Edit: Needed to create and edit identity posture rules. Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

[/only]

[only XDR]

- View/Edit: Needed to create and edit identity posture rules. Requires a Cloud Posture Security or Cloud Runtime Security license.

[/only]

|
| Dashboards | Enabled | Required to open the Identity Security dashboard. The **Create Dashboards** and **Edit Public Dashboards** options aren't needed. |
| Trusted Entities | View or View/Edit | Cloud Identity Security. Controls the trusted domains and trusted users used to classify external identities. |
| Action Center | View/Edit | Strongly Recommended. Required to track and execute active response actions against compromised identities (for example, disabling accounts or forcing MFA). |
| Query Center & Query Library | View or View/Edit | Strongly Recommended. Required to run and save XQL investigations on complex identity data. |
| Asset Inventory & Asset Groups | View | Strongly Recommended. Provides broader context for the affected identities and how they map to organizational assets. |
| Cloud Security & Compute Policies | View | Strongly Recommended. Dictates the overarching cloud posture and CWP policies governing the identities. |
| Credentials | View | Strongly Recommended. Needed to view the integrations and connections linking Cortex to cloud and identity providers (such as AWS, Okta, or Microsoft Entra ID). |
| Playbooks & Scripts | View | Strongly Recommended. Used for automated identity remediation, such as auto-disabling compromised accounts or alerting identity owners. |
| Reports & Compliance | View | Recommended. General Reports, Compliance Reports, and Catalog & Assessment Profiles often include identity posture data and frameworks requiring identity security controls. |
