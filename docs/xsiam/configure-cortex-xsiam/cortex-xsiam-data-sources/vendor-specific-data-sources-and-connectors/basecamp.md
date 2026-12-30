# Basecamp

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Basecamp
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/basecamp
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/basecamp
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/basecamp
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Use Basecamp data with Cortex XSIAM.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

### How to configure the Basecamp connector

Cortex XSIAM supports Basecamp accounts with Admin or Owner privileges.

To access Basecamp, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Client ID:** A unique identifier for your application, generated when you register an app in the 37signals Launchpad. Cortex XSIAM uses this value to identify your integration.
* **Client Secret:** A secret key generated within your registered Basecamp application. Cortex XSIAM uses the Client ID and Client Secret to authenticate to the Basecamp API.

Perform the following procedures in the order that they appear below.

#### Task 1: Create a Basecamp App

1. Navigate to the [37signals Launchpad](https://launchpad.37signals.com/) and log in using your credentials.
2. Click **Register another application**.
3. Enter your **App Name** (for example, `Cortex_Integration_YourOrg`).
4. Enter your **Company Name** and **Website URL**.
5. Under **Redirect URIs**, enter the specific URLs provided by the Cortex onboarding team for your environment.
6. Click **Save**.

#### Task 2: Retrieve Your Client ID and Client Secret

1. In the Launchpad, click on your registered application.
2. Locate the **Client ID** and **Client Secret**.
3.  Copy both values and store them securely.

    > Do not continue to the next step unless you have copied the Client ID and Client Secret. You must provide these values to Cortex XSIAM during the onboarding process.

#### Task 3: Connect Basecamp to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Basecamp.
4. Under **Recommended**, hover over the new Basecamp integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Client ID** and **Client Secret** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. Click **Connect**. Cortex XSIAM redirects you to the Basecamp login screen.
10. Log in with your Basecamp Admin or Owner credentials if prompted.
11. Review the permission request from your custom app and click **Allow** to grant Cortex XSIAM access to the requested data.
12. A confirmation message shows that Basecamp is successfully connected. Confirm the **Summary** details and click **Save instance**.
