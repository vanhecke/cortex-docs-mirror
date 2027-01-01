---
description: >-
  Review the Google Cloud role that lets the Cortex Cloud DSPM scanner read
  credentials in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Secret Manager Secret Accessor (roles/secretmanager.secretAccessor)

Google Cloud predefined role that lets the DSPM scanner read secret values from Secret Manager. The secrets store the credentials for scan targets.

|                  |                                                                  |
| ---------------- | ---------------------------------------------------------------- |
| Created          | For every outpost.                                               |
| Assigned to      | The DSPM scanner service account (`dspm-scan-runner`).           |
| Assignment scope | Outpost project only.                                            |
| Used by          | The DSPM scanner VMs, to read the credentials that a scan needs. |

{% hint style="info" %}
**Note:** If proxy authentication is turned on, the Cortex Cloud service account (`cortex-engine`) also gets this role, only on the secret that stores the proxy credentials.
{% endhint %}

**`roles/secretmanager.secretAccessor` permissions:**

| Permission                           | Purpose                                                                                                                                                                                                                                  |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/secretmanager.secretAccessor` | Read secret values from Secret Manager. This permission allows the DSPM scanner or container registry scanner to retrieve credentials needed to access Cloud SQL databases, customer container registries, or other protected resources. |
