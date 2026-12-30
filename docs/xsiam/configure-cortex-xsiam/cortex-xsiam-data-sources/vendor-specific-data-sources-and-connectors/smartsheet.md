# Smartsheet

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Smartsheet
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/smartsheet
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/smartsheet
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/smartsheet
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Use Smartsheet data with Cortex XSIAM.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.
* **Identity Posture:** Maintain visibility and control over Smartsheet identities, including users, groups, roles, and privileges.

### How to configure the Smartsheet connector

To access Smartsheet, Cortex XSIAM requires the following information, which you will specify during the connection process.

* Client ID
* Client Secret
* Data region

**Prerequisites:** You must have a Smartsheet **Enterprise** plan. Audit log collection also requires the **Event Reporting** premium add-on. You must have the **System Admin** role to create an OAuth app.

### Task 1: Connect to the Smartsheet API

1.  Log in to [Smartsheet](https://app.smartsheet.com). Select your **data region** during login.

    > **Note:** For the Government region, log in at `https://app.smartsheetgov.com/b/m`.
2. Click the profile icon in the bottom-left corner and select **Developer Tools**.
3. Click **Create New App**.
4. Enter the required details and click **Save**.
5. Copy the **Client ID** and **Client Secret**.
6. In the **App Redirect URL** field, enter the redirect URL from the Smartsheet posture onboarding page in Cortex XSIAM.

### Task 2: Connect Smartsheet to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** > **Data Sources & Integrations**.
2. Click **+ Add new**.
3. On the **Add Data Sources or Integrations** page, search for **Smartsheet**.
4. Hover over the Smartsheet integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a **Name** for your application.
6. Under **Default Capabilities**, select Security Posture, Identity Posture, or both. Click **Next**.
7. Under **Connection**, provide the following:
   * **Client ID**: The Client ID of the OAuth app.
   * **Client Secret**: The Client Secret of the OAuth app.
   * **Data region**: The Smartsheet region where your organization's data is stored. Supported regions are North America, European Union, Australia, and Government Sector.
8. Click **Next**.
9. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments. Click **Next**.
10. A confirmation message indicates that Smartsheet is successfully connected. Confirm the **Summary** details and click **Save instance**.
