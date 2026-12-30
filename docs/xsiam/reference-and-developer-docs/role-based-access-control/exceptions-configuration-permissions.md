# Exceptions Configuration permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Exceptions Configuration permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Configure issue exclusion permissions in Cortex XSIAM.

Exceptions Configuration permission controls how security teams manage alert/issue suppression and exception workflows. It provides mechanisms to:

* Suppress false-positive issues by creating exclusion rules that automatically prevent matching issues from being generated.
* Manage exception rules that define conditions under which issues are treated as exceptions (requiring approval workflows).
* Configure approval workflows for exception management, including designating approvers and toggling approval requirements.

Exceptions Configuration includes the following permissions:

* **Issue Exclusions**: Controls exclusion rules, and creating exclusions when resolving a case.
* **Exception Management Admin**: Controls exception rules.
* **Exception Approver Admin**: Controls the exception approval workflow, including approval settings, approvers, and approving or rejecting exceptions.

These permissions depend on each other. Consider them together when you configure a role.

### Permissions required for each action

The following table lists the permission required for each action or view.

#### Pages

| Action or view | Required permissions | Notes |
| --- | --- | --- |
| View the Combined **Issue Exception & Exclusion** page | **Issue Exclusions**: View |  |
AND
**Exception Management Admin**: View
 | Requires exception management to be enabled on the tenant.                                                                                                                                   |
| View the Standalone **Issue Exclusions** page          | **Issue Exclusions**: View                                                                                       | Displayed instead of the **Issue Exception & Exclusion** page when exception management is disabled on the tenant, or when the user doesn't have **Exception Management Admin** permissions. |

#### Exclusion rules

| Action or view | Required permissions | Notes |
| --- | --- | --- |
| View exclusion rules and their details | **Issue Exclusions**: View |  |
| Create an exclusion rule | **Issue Exclusions**: View/Edit |  |
| Edit, delete, enable, or disable an exclusion rule | **Issue Exclusions**: View/Edit |  |

#### Excluding individual or bulk issues

| Action or view | Required permissions | Notes |
| --- | --- | --- |
| Exclude an issue when resolving a case |  |  |
(**Resolve & Create Exclusion** or **Create Exclusion**)
                                                       | **Issue Exclusions**: View/Edit                                                                                                                                 |                                              |
| Exclude an issue from the **Cases** and **Issues** pages right-click menu
(**Manage Issue** → **Exclude Issue**) or hover action
 | **Issue Exclusions**: View/Edit
OR
the **Exclude Single Issues** sub-permission under Cases and Issues permissions
 | Includes excluding multiple selected issues. |
| Exclude an issue from the **Issues & Insights** table in a case                                                                                                                                   | **Issue Exclusions**: View/Edit
OR
the **Exclude Single Issues** sub-permission under Cases and Issues permissions
 | Includes excluding multiple selected issues. |
| Undo an issue exclusion                                                                                                                                                                           | **Issue Exclusions**: View/Edit                                                                                                                                 |                                              |
| Exclude a health issue                                                                                                                                                                            | **Issue Exclusions**: View/Edit                                                                                                                                 |                                              |

#### Exception rules

| Action or view | Required permissions | Notes |
| --- | --- | --- |
| View exception rules and their details |  |  |
(Exception Rules tab on **Issue Exception & Exclusion** page)
 | **Exception Management Admin**: View
AND
**Issue Exclusions**: View.
 |                                                            |
| Create an exception rule                                                                                                            | **Exception Management Admin**: View/Edit                                                                         |                                                            |
| Create an exception from the Issues table (**Except Issue**)                                                                        | **Exception Management Admin**: View/Edit                                                                         | Requires exception management to be enabled on the tenant. |
| Disable an exception rule                                                                                                           | **Exception Management Admin**: View/Edit                                                                         | Exception rules can't be edited.                           |

#### Exception approval

| Action or view | Required permissions | Notes |
| --- | --- | --- |
| View the **Exception Management** settings (**Settings** → **Configurations** → **General**), including **Approval Required** and the approvers list | **Exception Approver Admin**: View | Requires exception management to be enabled on the tenant. |
| Enable or disable **Approval Required**, and add or remove approvers | **Exception Approver Admin**: View/Edit | When approval is required, you can't remove the last approver. You also can't remove an approver who has pending exceptions. |
| Approve or reject a pending exception | **Exception Approver Admin**: View/Edit |  |

#### Public API

| Action or view | Required permissions | Notes |
| --- | --- | --- |
| Create or disable an exception | **Exception Management Admin**: View/Edit |  |
OR
**Exception Approver Admin**: View/Edit
 |       |
| Search exceptions              | **Exception Management Admin**: View
OR
**Exception Approver Admin**: View
           |       |

For detailed access guidance, see:

* [Issue Exclusions permissions](exceptions-configuration-permissions/issue-exclusions-permissions.md)
* [Exception Management Admin permissions](exceptions-configuration-permissions/exception-management-admin-permissions.md)
* [Exception Approver Admin permissions](exceptions-configuration-permissions/exception-approver-admin-permissions.md)
