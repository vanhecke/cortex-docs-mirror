# Qualtrics

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Qualtrics
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/qualtrics/qualtrics
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/qualtrics
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Configure Qualtrics SaaS security posture monitoring for Cortex XSIAM.

The capabilities and sub-capabilities listed for this connector are available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex Cloud Posture Security license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **Security Posture:** Detect, monitor and alert on settings of your SaaS application.
  * `saas-posture-config-remediation`: Help remediate the misconfigured security settings of your SaaS application.
* **Identity Posture:** Maintain visibility and control over Qualtrics identities, including users, groups, roles, and privileges.

### How to configure the Qualtrics connector

To access Qualtrics, Cortex XSIAM requires the following information, which you will specify during the connection process.

* Organization ID
* Datacenter ID
* SSO display name

#### Task 1: Connect to the Qualtrics API

1. Identify your **Organization ID**. After you log in to Qualtrics XM, your organization ID appears in the Qualtrics XM URL in the format `<org-ID>.qualtrics.com`.
2. To get the Datacenter ID:
   1. Select **Account Settings**.
   2. Navigate to the **Qualtrics IDs** tab.
   3. Look under the **User** section to find your Datacenter ID (e.g., `az1`, `co1`, `ca1`, `pdx1`)
3. Identify your **SSO display name**. To get the display name, go to **Admin** > **Organization Settings** > **SSO** and open the **Edit** page for the SSO connection.

#### Task 2: Connect Qualtrics to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** > **Data Sources & Integrations**.
2. Click **+ Add new**.
3. On the **Add Data Sources or Integrations** page, search for **Qualtrics**.
4. Under **Recommended**, hover over the Qualtrics integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a **Name** for your application.
6. Under **Select Capabilities**, select Security Posture, Identity Posture, or both. Click **Next**.
7. Under **Connection**, provide the following:
   * **Organization ID**
   * **Datacenter ID**
   * **SSO display name**
8. Click **Next**.
9. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments. Click **Next**.
10. A confirmation message indicates that Qualtrics is successfully connected. Confirm the **Summary** details and click **Save instance**.
