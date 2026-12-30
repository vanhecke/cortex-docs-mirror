# BambooHR

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > BambooHR
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/bamboohr
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/bamboohr
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/bamboohr
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Use BambooHR data with Cortex XSIAM.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **SaaS Posture** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

### How to configure the BambooHR connector

Cortex XSIAM accesses your BambooHR instance using an API credential.

To access BambooHR, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Subdomain:** The subdomain in your BambooHR company URL. For example, in `https://yourcompany.bamboohr.com`, the subdomain is `yourcompany`.
* **API Key:** The BambooHR API key that Cortex XSIAM uses to authenticate to your instance.

Perform the following procedures in the order that they appear below.

#### Task 1: Collect Information for Accessing Your BambooHR Instance

1. Identify the value for **Subdomain**. The subdomain in your BambooHR company URL. For example, in `https://yourcompany.bamboohr.com`, the subdomain is `yourcompany`.
2.  Identify the value for **API Key**. The BambooHR API key that Cortex XSIAM uses to authenticate to your instance.

    > Do not continue to the next step unless you have collected all two values: Subdomain and API Key. You must provide them to Cortex XSIAM during the onboarding process.

#### Task 2: Connect BambooHR to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for BambooHR.
4. Under **Recommended**, hover over the new BambooHR integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Subdomain** and **API Key** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that BambooHR is successfully connected. Confirm the **Summary** details and click **Save instance**.
