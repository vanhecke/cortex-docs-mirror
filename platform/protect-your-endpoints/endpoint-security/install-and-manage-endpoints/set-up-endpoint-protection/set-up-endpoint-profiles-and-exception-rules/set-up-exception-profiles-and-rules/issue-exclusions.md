# Issue exclusions
> Manage issue exclusions to suppress selected endpoint security issues in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/issue-exclusions, cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/issue-exclusions, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/issue-exclusions

**Note:**
**Required RBAC permissions**

* To view the **Issue Exception & Exclusion Rules** page you must have one of the following permissions:
  * At least **View** permission to **Exception Configuration > Issue Exclusions**.
  * View permission to **Exception Configuration > Exception Management Admin**.
* To create issue exclusions, you must have **View/Edit** permission **Exception Configuration > Issue Exclusions.**

For more information, see [Issue Exclusions permissions](../../../../../../reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/issue-exclusions-permissions.md).

An Issue Exclusion is a rule that contains a set of issue match criteria for issues that you want to suppress in Cortex. You can add an Issue Exclusion rule from scratch, or base the exclusion on issues that you investigate in a case. After you create an exclusion rule, Cortex excludes the issues that match the criteria from cases and search query results, and no longer saves any of the matching issues that are generated in the future. If you select to apply the policy to historic results as well as future alerts, Cortex displays the historic alerts as unavailable.

[only XSIAM]

**Note:**
* The agent continues to generate excluded issues on the endpoint, but they are not saved or displayed in Cortex XSIAM. Configuration of an issue exclusion does not remove or delete any of the logs that would have triggered the issue notification.
* You can also set up issue exceptions by creating global endpoint policy exceptions. For more information, see Add a global endpoint policy exception.
* Cortex XSIAM supports exclusion of up to 100,000 issues.

[/only]

[only XDR CLOUD-RT]

**Note:**
* The agent continues to generate excluded issues on the endpoint, but they are not saved or displayed in Cortex. Configuration of an issue exclusion does not remove or delete any of the logs that would have triggered the issue notification.
* You can also set up issue exceptions by creating global endpoint policy exceptions. For more information, see [Add a global endpoint policy exception](add-a-legacy-exception-rule-for-endpoints/add-a-global-endpoint-policy-exception.md).
* Cortex supports exclusion of up to 100,000 issues.

[/only]

### **Navigate to the Issue Exception & Exclusion Rules page**

The navigation path depends on your tenant configuration. Take one of the following paths:

* **Settings** → **Issue Exception & Exclusion**
* **Settings** → **Exception Management** → **Issue Exception & Exclusion**

Open the **Exclusion Rules** tab to see all configured issue exclusion rules.

**Note:**
This page also includes the Exception Rules tab. To view exception rules you must have at least **View** permission for **Exception Management Admin**.

#### Exclusion rules reference table

The following table describes both the default fields and additional optional fields that you can add to the exclusions rules table, and lists the fields in alphabetical order.

[only XSIAM]

| Field | Description |
|---|---|
| [icon: check box] | Checkbox to select one or more issue exclusions on which you want to perform actions. |
| Backward Scan Status | Exclusion policy status for historic data, either enabled if you want to apply the policy to previous issues, or disabled if you don’t want to apply the policy to previous issues. |
| Comment | Administrator-provided comment that describes the purpose or reason for the exclusion policy. |
| Description | Text summary of the policy that displays the match criteria. |
| Exclusion ID | Rule ID |
| Modification Date | Date and time when the exclusion policy was created or modified. |
| Name | Descriptive name provided to identify the exclusion policy. |
| Policy ID | Unique ID assigned to the exclusion policy. |
| Status | Exclusion policy status, either enabled or disabled. |
| User | User that last modified the exclusion policy. |
| User Email | The administrative user's email address. |

[/only]

[only XDR CLOUD-RT]

| Field | Description |
|---|---|
| [icon: check box] | Checkbox to select one or more issue exclusions on which you want to perform actions. |
| Backward Scan Status | Exclusion policy status for historic data, either enabled if you want to apply the policy to previous issues, or disabled if you don’t want to apply the policy to previous issues. |
| Comment | Administrator-provided comment that describes the purpose or reason for the exclusion policy. |
| Description | Text summary of the policy that displays the match criteria. |
| Modification Date | Date and time when the exclusion policy was created or modified. |
| Name | Descriptive name provided to identify the exclusion policy. |
| Policy ID | Unique ID assigned to the exclusion policy. |
| Status | Exclusion policy status, either enabled or disabled. |
| User | User that last modified the exclusion policy. |
| User Email | The administrative user's email address. |

[/only]
