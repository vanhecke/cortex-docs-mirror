# Using Backlog

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Backlog baseline > Using Backlog
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/backlog-baseline/using-backlog
Products: cortex-cloud, appsec
Summary: Use Backlog and New issue classifications across the platform.
You can leverage the **Backlog** and **New** issue classifications across the platform as follows.

* **Role-Based Access Control (RBAC) / Standard-Based Access Control (SBAC)**: Access and permissions will be managed systematically:
  * By default, only **AppSec Admins** have permission to configure the **Treat existing SBOM findings as new** setting
  * The **Treat existing SBOM findings as new** setting controls how SBOM-originated findings are classified against the Backlog/New baseline. The setting is on by default: SBOM findings are classified as New regardless of when they were first detected. When off, only vulnerabilities detected from the next scan onward are classified as New. The classification is set once, at detection, and changing the setting does not reclassify existing findings. To configure, see [#treat-existing-sbom-findings-as-new](../../settings/application-security-settings/issues-and-findings-settings.md)
  * Permissions for all other capabilities, such as viewing issues or applying policies, are defined by the existing RBAC/SBAC policies and the user's specific issue management capabilities
* **Policies/Scope**: The system supports **Backlog** and **New** attributes for policies, allowing for differentiated enforcement. Refer to [Create a policy](../unified-application-security-policies/tenant-ui-workflow/create-a-policy.md) for more information
* **Multi-Branch Support**: The Backlog/New classification is consistent across development workflows:
  * The Backlog/New classification is maintained independently for every branch
  * The system allows policies to be defined and applied for specific branches, enabling you to tailor security rules (for example, enforcing stricter policies for **New** critical issues on main branches, or allowing **Backlog** issues on development branches) based on their classification
* You can filter the **Cortex Cloud Application Security dashboard** to display information according to the Backlog/New classification
* **Issues and Findings**: The Backlog/New classification is standardized across data for both findings and issues under the **Backlog Status** field, which is found under the **Overview** tab of both findings and issues side cards. For example, refer to Navigate to secrets issues
