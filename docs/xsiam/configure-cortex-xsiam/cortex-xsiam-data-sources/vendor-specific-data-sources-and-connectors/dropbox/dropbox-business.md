# Dropbox Business

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Dropbox > Dropbox Business
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/dropbox/dropbox-business
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/dropbox-business
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Use Dropbox Business data with Cortex XSIAM.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

### How to configure the Dropbox Business connector

Cortex XSIAM supports Dropbox Business accounts with Team Admin privileges.

To access Dropbox Business, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **App Key:** A unique identifier for your Dropbox application, generated when you create an app in the Dropbox App Console. Cortex XSIAM uses this value to identify your integration.
* **App Secret:** A secret key generated within your Dropbox application. Cortex XSIAM uses the App Key and App Secret to authenticate to the Dropbox API.

Perform the following procedures in the order that they appear below.

#### Task 1: Create a Dropbox App

1. Navigate to the [Dropbox App Console](https://www.dropbox.com/developers/apps) and log in using your Dropbox account.
2. Click **Create app**.
3. Under **Choose an API**, select **Scoped Access**.
4. Under **Choose the type of access you need**, select **Full Dropbox** for complete visibility across your organization.
5. Enter a name for your app (for example, `Cortex_Integration_YourOrg`) and click **Create app**.
6. In the app settings, scroll to the **Redirect URIs** section and add the following URLs:
   * `<url-1>`
   * `<url-2>`
7. Navigate to the **Permissions** tab and select the following required scopes:
   * `team_info.read`
   * `events.read`
8. Click **Submit** to apply the permissions.

#### Task 2: Retrieve Your App Key and App Secret

1. In your app settings, locate the **App Key** and **App Secret**.
2. Click **Show** next to the **App Secret** to reveal it.
3.  Copy both values and store them securely.

    > Do not continue to the next step unless you have copied the App Key and App Secret. You must provide these values to Cortex XSIAM during the onboarding process.

#### Task 3: Connect Dropbox Business to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Dropbox Business.
4. Under **Recommended**, hover over the new Dropbox Business integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **App Key** and **App Secret** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. Click **Connect**. Cortex XSIAM redirects you to the Dropbox login screen.
10. Log in with your Dropbox Team Admin credentials if prompted.
11. Review the permission request from your custom app and click **Allow** to grant Cortex XSIAM access to the requested data.
12. A confirmation message shows that Dropbox Business is successfully connected. Confirm the **Summary** details and click **Save instance**.
