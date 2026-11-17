---
description: Learn about the Cloud Scan and Outpost Scan modes for Agentless disk scanning
tags:
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-xsiam
---

# ADS scan modes

ADS supports the following scan modes:

* **Cloud Scan** (recommended): Cortex Cloud scans your disks in a scanning environment that Palo Alto Networks fully manages.
* **Outpost Scan**: Cortex Cloud scans your disks in a dedicated cloud account that you own, called an outpost. For more information, see [When to choose outpost scan](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-fundamentals-and-planning#when-to-choose-outpost-scan).

{% hint style="info" %}
**Note**: ADS supports **Outpost Scan** on AWS, Azure and GCP. On OCI and Alibaba Cloud, ADS supports only **Cloud Scan**.
{% endhint %}
