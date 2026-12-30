# Featureos

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Featureos
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/featureos
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/featureos
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/featureos
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Use Featureos data with Cortex XSIAM.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

## How to configure the Featureos connector

Cortex XSIAM accesses your Featureos instance using the credentials of a Featureos account.

To access Featureos, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Org Name:** The name of your organization in Featureos. This is the subdomain in your Featureos URL.
* **Email:** The email address of the Featureos account that Cortex XSIAM uses to sign in to your instance.
* **Password:** The password for the Featureos account.

Perform the following procedures in the order that they appear below.

### Task 1: Collect Information for Accessing Your Featureos Instance

1.  Identify the Featureos account that Cortex XSIAM will use to access your Featureos instance.

    > Note the email and password for this account. You will provide them to Cortex XSIAM during the onboarding process.
2. Identify the value for **Org Name**. The name of your organization in Featureos. This is the subdomain in your Featureos URL.

### Task 2: Connect Featureos to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Featureos.
4. Under **Recommended**, hover over the new Featureos integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Org Name**, **Email**, and **Password** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Featureos is successfully connected. Confirm the **Summary** details and click **Save instance**.
