# Manage cloud workload policies

Path: Kubernetes Security > Cloud workload policies and rules > Cloud workload policies > Manage cloud workload policies
Source: https://cortex-docs.paloaltonetworks.com/kubernetes-security/cloud-workload-policies-and-rules/cloud-workload-policies/manage-cloud-workload-policies
Products: cortex-cloud, kspm
Summary: Create, copy, edit, enable, disable, and delete cloud workload policies.
To create a policy, see the topic for its type:

| Policy type | Create it in |
| --- | --- |
| Misconfiguration | [Misconfiguration policies](manage-cloud-workload-policies/misconfiguration-policies.md) |
| Malware | [Malware policies](manage-cloud-workload-policies/malware-policies.md) |
| Secret | [Secret policies](manage-cloud-workload-policies/secret-policies.md) |
| Trusted image | [Trusted image policies](manage-cloud-workload-policies/trusted-image-policies.md) |
| Admission Security | [Admission Security policies](manage-cloud-workload-policies/admission-security-policies.md) |

All the procedures below start on the **Cloud Workload** policies page: **Posture Management** → **Rules & Policies** → **Policies** → **Cloud Workload**.

### Enable or disable a policy [](#enable-or-disable-a-policy)

A disabled policy stays in the list but isn't evaluated, so it creates no issues and blocks nothing.

1. Select the policy.
2. On the **Details** page, use the toggle at the top.

### Copy a policy [](#copy-a-policy)

Copy a policy to reuse its rules with a different scope or action, for example, to report in one environment and block in another.

1. Select the policy.
2. On the **Details** page, select **More Options** (**⋮**) → **Save as new**.
3. Update the name, conditions, scope, or action.
4. Select **Done**.

### Edit a policy [](#edit-a-policy)

1. Select the policy.
2. On the **Details** page, select **Edit**.
3. Make your changes.
4. Select **Done**.

> **Warning:** **Important**
>
> Changing the action to **Prevent and Create an Issue** or widening the scope can block deployments that were allowed before. Review the policy's existing issues first.

### Delete a policy [](#delete-a-policy)

1. Select the policy.
2. On the **Details** page, select **More Options** (**⋮**) → **Delete policy**.
3. Select **Delete** to confirm.

To temporarily stop a policy, disable it instead of deleting.
