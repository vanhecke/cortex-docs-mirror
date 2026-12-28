---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud requests for the ADS
  Outpost Role (ADSOutpostRole-{suffix}) in the Agentless Disk Scanning (ADS)
  capability.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# ADS Outpost Role (ADSOutpostRole-{suffix})

Custom Azure RBAC role granting read access to snapshots.

{% hint style="info" %}
**Note**: With Terraform subscription onboarding, this role is created as `ADSOutpost-{suffix}`, without "Role" in the name. Terraform management group onboarding and both ARM onboarding paths create it as `ADSOutpostRole-{suffix}`.
{% endhint %}

|                  |                                                                |
| ---------------- | -------------------------------------------------------------- |
| Created when     | ADS capability enabled.                                        |
| Assigned to      | Cortex Cloud Service Principal.                                |
| Assignment scope | Matches the onboarded scope.                                   |
| Used by          | Cortex Cloud ADS, to read snapshot metadata during a scan run. |

**`ADSOutpostRole-{suffix}` permissions:**

| Permission                       | Description                                                   |
| -------------------------------- | ------------------------------------------------------------- |
| Microsoft.Compute/snapshots/read | Read snapshot metadata to manage ADS scan snapshot lifecycle. |
