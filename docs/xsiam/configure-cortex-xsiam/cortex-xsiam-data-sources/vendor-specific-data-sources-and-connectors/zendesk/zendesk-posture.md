# Zendesk (Posture)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Zendesk > Zendesk (Posture)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/zendesk/zendesk-posture
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/zendesk/zendesk-posture
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/zendesk/zendesk-posture
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Use Zendesk data with Cortex XSIAM.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.
* **Identity Posture:** Maintain visibility and control over Zendesk identities, including users, groups, roles, and privileges.

### How to configure the Zendesk connector

Cortex XSIAM supports Zendesk accounts on an Enterprise plan with Administrator access.

To access Zendesk, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Client ID:** The unique identifier (Identifier field) for your Zendesk OAuth client, generated when you create an OAuth client in the Zendesk Admin Center.
* **Client Secret:** The secret key generated during OAuth client creation. Cortex XSIAM uses the Client ID and Client Secret to authenticate to the Zendesk API using OAuth 2.0.

**Zendesk Subdomain:** The unique subdomain associated with your Zendesk account. Cortex XSIAM uses this value to route API calls to your specific Zendesk instance.

Perform the following procedures in the order that they appear below.

#### Task 1: Create an OAuth Client in Zendesk

1. Log in to your Zendesk account as an Administrator.
2. Navigate to the Admin Center by clicking the gear icon in the left navigation panel.
3. In the left sidebar, expand **Apps and Integrations** and select **OAuth clients** under the **API** section.
4. Click **Add OAuth client**.
5. Enter a **Name** (for example, `Cortex_Zendesk_Integration`) and a **Description**.
6. Click **Save**.

#### Task 2: Retrieve Your Client ID and Client Secret

1.  Immediately after saving, locate the **Secret** field. Copy this value — it is your **Client Secret**.

    > The Client Secret is shown only once. You must copy it before navigating away from this page.
2. Locate the **Identifier** field. This value is your **Client ID**.
3.  Store both values securely in a text file.

    > Do not continue to the next step unless you have copied both values. You must provide them to Cortex XSIAM during the onboarding process.

#### Task 3: Identify Your Zendesk Subdomain

1. In the Zendesk Admin Center, look at your browser's address bar.
2. Your subdomain is the portion of the URL that appears before `.zendesk.com`. For example, in `https://yourcompany.zendesk.com`, the subdomain is `yourcompany`.
3. Copy the subdomain and store it in a text file.

#### Task 4: Connect Zendesk to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Zendesk.
4. Under **Recommended**, hover over the new Zendesk integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Under **Default Capabilities**, select Security Posture, Identity Posture, or both. Click **Next**.
7. Under the **Connection** tab, enter the **Client ID**, **Client Secret**, and **Zendesk Subdomain** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Zendesk is successfully connected. Confirm the **Summary** details and click **Save instance**.
