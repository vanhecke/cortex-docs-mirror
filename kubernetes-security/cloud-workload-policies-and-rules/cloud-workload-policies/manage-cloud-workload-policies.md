---
description: Create, copy, edit, enable, disable, and delete cloud workload policies.
tags:
  - cortex-cloud
  - kspm
---

# Manage cloud workload policies

To create a policy, see the topic for its type:

| Policy type        | Create it in                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------- |
| Misconfiguration   | [Misconfiguration policies](manage-cloud-workload-policies/misconfiguration-policies)     |
| Malware            | [Malware policies](manage-cloud-workload-policies/malware-policies)                       |
| Secret             | [Secret policies](manage-cloud-workload-policies/secret-policies)                         |
| Trusted image      | [Trusted image policies](manage-cloud-workload-policies/trusted-image-policies)           |
| Admission Security | [Admission Security policies](manage-cloud-workload-policies/admission-security-policies) |

All the procedures below start on the **Cloud Workload** policies page: **Posture Management** → **Rules & Policies** → **Policies** → **Cloud Workload**.

### Enable or disable a policy <a href="#enable-or-disable-a-policy" id="enable-or-disable-a-policy"></a>

A disabled policy stays in the list but isn't evaluated, so it creates no issues and blocks nothing.

1. Select the policy.
2. On the **Details** page, use the toggle at the top.

### Copy a policy <a href="#copy-a-policy" id="copy-a-policy"></a>

Copy a policy to reuse its rules with a different scope or action, for example, to report in one environment and block in another.

1. Select the policy.
2. On the **Details** page, select **More Options** (**⋮**) → **Save as new**.
3. Update the name, conditions, scope, or action.
4. Select **Done**.

### Edit a policy <a href="#edit-a-policy" id="edit-a-policy"></a>

1. Select the policy.
2. On the **Details** page, select **Edit**.
3. Make your changes.
4. Select **Done**.

\{% hint style="warning" %\} **Important**

Changing the action to **Prevent and Create an Issue** or widening the scope can block deployments that were allowed before. Review the policy's existing issues first. \{% endhint %\}

### Delete a policy <a href="#delete-a-policy" id="delete-a-policy"></a>

1. Select the policy.
2. On the **Details** page, select **More Options** (**⋮**) → **Delete policy**.
3. Select **Delete** to confirm.

To temporarily stop a policy, disable it instead of deleting.
