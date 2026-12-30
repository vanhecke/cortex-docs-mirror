# Apollo.io

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Apollo.io
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/apollo.io/apollo.io
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/apollo.io
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/apollo.io/apollo.io
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Use Apollo.io data with Cortex XSIAM.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **Security Posture:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.
* **Identity Posture:** Maintain visibility and control over Apollo.io identities, including users, groups, roles, and privileges.

To configure this connector, follow the steps outlined in the configuration wizard.

### How to configure the Apollo.io connector

To access Apollo.io, Cortex XSIAM requires the following information, which you will specify during the connection process.

* API key

**Prerequisites:** You must have an Apollo.io account with the **Admin** role. Only admins can create API keys.

### Task 1: Connect to the Apollo.io API

1. Log in to [Apollo.io](https://app.apollo.io).
2. Click the **Settings** icon in the bottom-left corner and select **Admin Settings**.
3. Click **Integrations** in the bottom-left corner.
4. Under the **API** section, click **Connect**.
5. Click **API Keys**.
6. Click **Create new key**.
7. Create a new API key with **Set as master key** enabled. Copy the API key.

### Task 2: Connect Apollo.io to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** > **Data Sources & Integrations**.
2. Click **+ Add new**.
3. On the **Add Data Sources or Integrations** page, search for **Apollo.io**.
4. Hover over the Apollo.io integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a **Name** for your application.
6. Under **Default Capabilities**, select Security Posture, Identity Posture, or both. Click **Next**.
7. Under **Connection**, provide the following:
   * **API key**: The master API key generated for the Apollo.io administrator account.
8. Click **Next**.
9. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments. Click **Next**.
10. A confirmation message indicates that Apollo.io is successfully connected. Confirm the **Summary** details and click **Save instance**.
