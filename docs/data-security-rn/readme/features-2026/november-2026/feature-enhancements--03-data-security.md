# Feature Enhancements

Path: Cortex Data Security Release Information > Release Information > Features introduced in 2026 > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-data-security/readme/features-2026/november-2026/feature-enhancements
Products: cortex-data-security
Part: 3 of 3
### Data Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Data Detection and Response Dashboard | See where your sensitive data is exposed and which risks need attention first, all in one place. A Data Detection and Response (DDR) dashboard summarizes data security posture findings so you can track risk trends and prioritize follow-up. |
| Scan coverage metrics | Know how much of your data was actually scanned. Buckets and volumes report total objects, objects eligible for scanning, and objects successfully scanned, while databases report coverage at the asset level rather than per object. |
| Snowflake data coverage | Bring your Snowflake data under the same posture checks as the rest of your estate. Cortex Cloud connects to Snowflake so you can discover and review the data stored there from one place. |
| MongoDB access remediation guidance | Fix MongoDB onboarding permission problems yourself instead of raising a support case. When Cortex Cloud reports missing access for your MongoDB organization, it now shows the steps needed to restore the required permissions. |
| Pattern access investigation | Trace exactly who can reach your most sensitive data patterns. From the data pattern inventory, open a pattern to see the assets that contain it and the identities with access, then drill into any single asset or identity. |
| Unified DLP policy inventory | See every data loss prevention (DLP) policy across your providers in one inventory. Policies from Cortex Endpoint DLP and Microsoft Purview appear in the same list, and you can open any policy to review its rules, channels, data profiles, and the users and groups it covers. |
| Refreshed data security interface | Work across your data security posture in one consistent interface. The Data Patterns Inventory, data profile details, and the Create Data Pattern flow now follow the same layout, controls, and visual language as the rest of Cortex Cloud. |
| Refreshed data security pages | Navigate data security configuration with a consistent look and feel across Cortex Cloud. The data patterns, data profiles, and global settings pages now match the updated platform design. |
| Current data protection tables | Trust that your data protection tables show your latest changes. After you save or cancel a data pattern or data profile, the table refreshes automatically while still loading quickly when you return to it. |
| Phishing analysis for Saas | URL reputation lookups now enrich SaaS threat detections with known-malicious verdicts, and administrators can disable this inspection under Settings > Configuration > Cortex Analytics > Enable phishing analysis for SaaS. Currently only for Microsoft Teams. |

### Datasets

| FEATURE | DESCRIPTION |
| --- | --- |
| Multi-instance snapshot datasets | Snapshot datasets now support multiple collector instances. This allows several collector instances to save data to a snapshot dataset concurrently, without interfering with one another. |

### Identity Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Identity security dashboard | See the state of your identity security posture at a glance instead of assembling it from separate views. A new dashboard brings identity risk, coverage, and outstanding issues together in one place, so you can decide where to focus first. |
| AI service permission visibility | Control who can reach the AI services running in your cloud environments. Cortex Cloud now maps AI infrastructure across AWS, Azure, and Google Cloud into the access graph and access table, so you can see which identities can invoke, manage, or read from those resources. |
| Unused permissions metric | Right-size over-privileged identities using evidence rather than guesswork. A new unused permissions percentage shows how much of the access granted to a non-human identity or group went unused over the past 90 days, and you can sort and filter your inventory by it. |
| More cloud secrets tracked | Close the blind spots where long-lived credentials sit unnoticed in your cloud accounts. Your non-human identity inventory now covers Azure Active Directory client secrets, Azure storage account keys, Azure Key Vault secrets, SSH keys in Azure and Google Cloud, and Google Secret Manager versions. |
| Wider SaaS identity coverage | Gain visibility into identities across a far wider software as a service (SaaS) estate. Identity inventory now covers approximately 70 additional SaaS applications, so you can review their accounts and permissions alongside the services you already monitor. |
| Wider AWS resource coverage | See which AWS resources your cloud identities actually use. Cloud audit events now identify the target resource across a wider range of AWS API activity, giving least-privilege reviews more complete last-access data. |
| Okta group relationships | Trace Okta access through group membership when you investigate an identity. You can now see which groups an Okta user belongs to and which users belong to each Okta group, directly on the identity's Relationships tab. |
| Sensitive data access visibility | Prioritize the identities that put your sensitive data at risk. Sensitive data access columns now appear across the human, non-human, group, and policy inventories, and you can sort and filter on them in the Access table. |
| Evidence-backed permission recommendations | Right-size over-permissioned cloud identities with confidence in each recommendation. Least privilege access now draws on AWS IAM Access Advisor alongside observed activity, and a new Source column shows which evidence supports keeping or removing each action. |

### Investigation & Response

| FEATURE | DESCRIPTION |
| --- | --- |
| Identity Security dashboard | Prioritize identity risk across your cloud, SaaS, and on-premises environments from a single view. The Identity Security dashboard ranks your highest-risk identities by case severity and shows open case trends alongside conditional access attempt outcomes. |

### XQL

| FEATURE | DESCRIPTION |
| --- | --- |
| Scheduled query permission | Control who can work with scheduled queries independently of everything else in Query Center. A dedicated role-based access control (RBAC) permission for scheduled queries lets administrators grant or fully restrict that access on its own. |
| XQL export format options | Get query results into your downstream tools without manual conversion. When you export XQL results, you can now choose JSON or TSV output and apply GZIP compression. Very large result sets compress automatically so the download completes reliably. |
| XQL autocomplete control | Build multi-line queries without fighting the suggestion menu. A new server setting lets you accept Cortex Query Language (XQL) autocomplete suggestions with Tab only, so Enter inserts a new line instead of a suggestion. |
| New Math Functions in XQL | Accelerate your investigations and reduce manual errors with our expanded XQL math toolkit. New functions like max_by and min_by eliminate follow-up searches by returning peak records instantly, while tanh normalizes unbounded counts so outliers cannot dominate rankings. Additionally, tools like atan2 calculate true bearings from two values rather than simple ratios. To enable these advanced calculations directly within your initial query, we have added 13 new math functions to XQL across three categories:• Selection: max_by, min_by• Hyperbolic: sinh, cosh, tanh, coth, sech, csch• Inverse: asinh, acosh, atanh, atan, atan2 |
|  |  |
