---
description: Use Aptible data for Cortex Cloud.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Aptible

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **SaaS Posture** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

### How to configure the Aptible connector

Cortex Cloud accesses your Aptible instance using the credentials of a Aptible account.

To access Aptible, Cortex Cloud requires the following information, which you will specify during the connection process.

* **Email:** The email address of the Aptible account that Cortex Cloud uses to sign in to your instance. Required Permissions: The user must be assigned to the Rooms Collaborator role, or a role with greater permissions.
* **Password:** The password for the Aptible account.

Perform the following procedures in the order that they appear below.

#### Task 1: Collect Information for Accessing Your Aptible Instance

1.  Identify the Aptible account that Cortex Cloud will use to access your Aptible instance. Verify that the account has the required permissions for the Rooms Collaborator role.

    > Note the email and password for this account. You will provide them to Cortex Cloud during the onboarding process.

#### Task 2: Connect Aptible to Cortex Cloud

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Aptible.
4. Under **Recommended**, hover over the new Aptible integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Email** and **Password** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Aptible is successfully connected. Confirm the **Summary** details and click **Save instance**.
