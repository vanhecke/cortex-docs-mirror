# Issue exclusions

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up exception profiles and rules > Issue exclusions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/issue-exclusions
Products: cortex-xsiam
Summary: Manage issue exclusions to suppress selected endpoint security issues in Cortex XSIAM.
> **Note:** **Required RBAC permissions**
>
> **Note:** * To view the **Issue Exception & Exclusion Rules** page you must have one of the following permissions:
> * At least **View** permission to **Exception Configuration > Issue Exclusions**.
> **Note:** * View permission to **Exception Configuration > Exception Management Admin**.
> * To create issue exclusions, you must have **View/Edit** permission **Exception Configuration > Issue Exclusions.**
>
> **Note:** For more information, see [Issue Exclusions permissions](../../../../../../reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/issue-exclusions-permissions.md).

An Issue Exclusion is a rule that contains a set of issue match criteria for issues that you want to suppress in Cortex XSIAM. You can add an Issue Exclusion rule from scratch, or base the exclusion on issues that you investigate in a case. After you create an exclusion rule, Cortex XSIAM excludes the issues that match the criteria from cases and search query results, and no longer saves any of the matching issues that are generated in the future. If you select to apply the policy to historic results as well as future alerts, Cortex XSIAM displays the historic alerts as unavailable.

> **Note:** ### Note
>
> **Note:** * The agent continues to generate excluded issues on the endpoint, but they are not saved or displayed in Cortex XSIAM. Configuration of an issue exclusion does not remove or delete any of the logs that would have triggered the issue notification.
> * You can also set up issue exceptions by creating global endpoint policy exceptions. For more information, see [Add a global endpoint policy exception](#UUID-7f8ab5bb-a9e1-9a16-acbf-13dfea5763bb).
> **Note:** * Cortex XSIAM supports exclusion of up to 100,000 issues.

### **Navigate to the Issue Exception & Exclusion Rules page**

The navigation path depends on your tenant configuration. Take one of the following paths:

* **Settings** → **Issue Exception & Exclusion**
* **Settings** → **Exception Management** → **Issue Exception & Exclusion**

Open the **Exclusion Rules** tab to see all configured issue exclusion rules.

> **Note:** This page also includes the Exception Rules tab. To view exception rules you must have at least **View** permission for **Exception Management Admin**.

#### Exclusion rules reference table

The following table describes both the default fields and additional optional fields that you can add to the exclusions rules table, and lists the fields in alphabetical order.

| Field | Description |
| --- | --- |
| [image: check-box.png] | Checkbox to select one or more issue exclusions on which you want to perform actions. |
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
