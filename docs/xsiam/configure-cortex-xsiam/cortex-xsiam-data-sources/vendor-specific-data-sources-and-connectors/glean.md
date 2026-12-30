# Glean

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Glean
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/glean
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/glean
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/glean
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Use Glean data with Cortex XSIAM.

This capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, Cortex Cloud Posture Security license, or Cortex XSIAM Enterprise license with Cloud Posture Security license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* Agent Security Scanning

### How to configure the Glean connector

To access Glean, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Instance URL:** The complete backend URL for your Glean organization, typically in the format `https://<tenant-name>-be.glean.com`.
* **Glean API Token:** An API token generated from the Glean Admin Console. Cortex XSIAM uses this token to authenticate to the Glean API.

Perform the following procedures in the order that they appear below.

#### Task 1: Identify Your Instance URL

1. Log in to your Glean web app at [https://app.glean.com](https://app.glean.com).
2. Navigate to the Glean About page at [https://app.glean.com/admin/about-glean](https://app.glean.com/admin/about-glean).
3. Under **Server instance**, copy your organization's complete backend URL (for example, `https://yourcompany-be.glean.com`) and store it in a text file.

#### Task 2: Generate a Glean API Token

1. Log in to your Glean workspace as an administrator.
2. Navigate to the **Admin Console**.
3. Go to the **API tokens** page.
4. Click **Add token** in the top-right corner.
5. Enter a name for the token, configure the expiration date, and select the required scope permissions.
6.  Copy the generated token and store it securely.

    > Do not continue to the next step unless you have copied the token. You must provide this value to Cortex XSIAM during the onboarding process.

#### Task 3: Connect Glean to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Glean.
4. Under **Recommended**, hover over the new Glean integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Glean Agents** under **Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Instance URL** and **Glean API Token** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Glean is successfully connected. Confirm the **Summary** details and click **Save instance**.
