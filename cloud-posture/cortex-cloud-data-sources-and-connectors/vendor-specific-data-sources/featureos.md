---
description: Use Featureos data for Cortex Cloud.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Featureos

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

## How to configure the Featureos connector

Cortex Cloud accesses your Featureos instance using the credentials of a Featureos account.

To access Featureos, Cortex Cloud requires the following information, which you will specify during the connection process.

* **Org Name:** The name of your organization in Featureos. This is the subdomain in your Featureos URL.
* **Email:** The email address of the Featureos account that Cortex Cloud uses to sign in to your instance.
* **Password:** The password for the Featureos account.

Perform the following procedures in the order that they appear below.

### Task 1: Collect Information for Accessing Your Featureos Instance

1.  Identify the Featureos account that Cortex Cloud will use to access your Featureos instance.

    > Note the email and password for this account. You will provide them to Cortex Cloud during the onboarding process.
2. Identify the value for **Org Name**. The name of your organization in Featureos. This is the subdomain in your Featureos URL.

### Task 2: Connect Featureos to Cortex Cloud

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Featureos.
4. Under **Recommended**, hover over the new Featureos integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Org Name**, **Email**, and **Password** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Featureos is successfully connected. Confirm the **Summary** details and click **Save instance**.
