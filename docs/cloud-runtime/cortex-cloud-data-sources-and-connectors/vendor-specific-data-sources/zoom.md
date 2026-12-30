# Zoom

Path: Cortex Cloud Runtime Security > Cortex Cloud Data Sources and Connectors > Vendor-specific data sources and connectors > Zoom
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/zoom
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/zoom
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Use Zoom data with Cortex Cloud Runtime Security.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

**SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.

**saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

**Identity Posture:** Maintain visibility and control over Zoom identities, including users, groups, roles, and privileges.

### How to configure the Zoom connector

To access Zoom, Cortex Cloud Runtime Security requires the following information, which you will specify during the connection process.

* **Account ID:** A unique identifier for your Zoom account.
* **Client ID:** The client identifier generated when you create a Server-to-Server OAuth app in the Zoom Marketplace.
* **Client Secret:** The client secret generated when you create a Server-to-Server OAuth app in the Zoom Marketplace. Cortex Cloud Runtime Security uses the Client ID and Client Secret to authenticate to the Zoom API.

Perform the following procedures in the order that they appear below.

#### Task 1: Create a Server-to-Server OAuth App in Zoom

1. Navigate to [https://marketplace.zoom.us/](https://marketplace.zoom.us/) and sign in to your account.
2. Select **Developer** in the bottom-left corner to open the developer console.
3. In the top navigation bar, click the **Develop** dropdown and select **Build App**.
4. Locate the **Server-to-Server OAuth** app type and click **Create**.
5. Enter a name for your application and click **Create**.
6.  Copy your **Account ID**, **Client ID**, and **Client Secret** and paste them into a text file.

    > Do not continue to the next step unless you have copied all three values. You must provide this information to Cortex Cloud Runtime Security during the onboarding process.
7. Click **Continue** and complete the required basic information fields.
8. Add the following scopes for SSPM scanning:
   * `account:read:lock_settings:admin`
   * `account:read:settings:admin`
   * `user:read:user:admin`
   * `user:read:user:master`
9. Activate the application.

#### Task 2: Connect Zoom to Cortex Cloud Runtime Security

1. In Cortex Cloud Runtime Security, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Zoom.
4. Under **Recommended**, hover over the new Zoom integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Under **Default Capabilities**, select Security Posture, Identity Posture, or both. Click **Next**.
7. Under the **Connection** tab, enter the **Account ID**, **Client ID**, and **Client Secret** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Zoom is successfully connected. Confirm the **Summary** details and click **Save instance**.
