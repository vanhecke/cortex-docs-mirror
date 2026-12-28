---
description: Create a forensic investigation, assign access, and start a data collection.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Create a new investigation

Create a forensic investigation to group data collections, alerts, and evidence for a single case.

1. Go to **Investigation & Response** → **Forensics**.
2. Select **New Investigation**.
3. Enter an investigation name and optional description.
4. In **Permissions**, select users who can access the investigation data.

{% hint style="info" %}
To assign investigation permissions, enable Scope-Based Access Control (SBAC). See [User permissions](user-permissions).
{% endhint %}

5. Select **Save** to create the investigation.
6. Select **Save & Start a Collection** to add data immediately.
7. In **New Collection**, select [Hunting](../data-collection/hunting) or [Triage](../data-collection/triage).
8. Configure the time zone and timestamp format from **UTC Timezone**, if needed. See [Configure server settings](../../../../../onboard-and-configure/post-deployment-steps/set-up-your-environment/configure-server-settings).

***
