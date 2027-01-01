---
description: >-
  Review the Google Cloud role that Cortex Cloud uses to start VMs with the
  outpost service accounts.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Service Account User (roles/iam.serviceAccountUser)

Google Cloud predefined role that lets Cortex Cloud start VMs that run as the scanner and proxy service accounts. Each VM then has only the permissions of its own service account.

|                  |                                                                                                                                                                         |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                                                                                      |
| Assigned to      | The Cortex Cloud service account (`cortex-engine`).                                                                                                                     |
| Assignment scope | The scanner service accounts (`scan-runner`, `dspm-scan-runner`, `registry-scan-runner`, and `scanner-of-runner`) and the proxy service account (`outpost-proxy`) only. |
| Used by          | Cortex Cloud, to start scanner and proxy VMs.                                                                                                                           |

{% hint style="info" %}
**Note:** If **Outpost networking** is set to **Egress routing off**, the outpost has no proxy VM, so the template doesn't create the `outpost-proxy` service account.
{% endhint %}

**`roles/iam.serviceAccountUser` permissions:**

| Permission                     | Purpose                                                                                                                                                                                                                             |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/iam.serviceAccountUser` | Act as a service account. This permission enables Cortex to launch Compute instances with specific service account identities, such as the scan runner or proxy, ensuring they have the precise permissions needed for their tasks. |
