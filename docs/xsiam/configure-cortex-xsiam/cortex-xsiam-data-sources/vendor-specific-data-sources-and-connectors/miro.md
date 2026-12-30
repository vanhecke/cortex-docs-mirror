# Miro

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Miro
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/miro
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/miro
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/miro
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Use Miro data with Cortex XSIAM.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* **SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.
* **Identity Posture:** Maintain visibility and control over Miro identities, including users, groups, roles, and privileges.

### How to configure the Miro connector

Cortex XSIAM supports Miro accounts on an Enterprise plan with Company Admin privileges.

> **Note:** If you need to connect the same Miro team again, you must use either a different user account or a different app (Client ID and Client Secret).

To access Miro, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Client ID:** The public identifier for your Miro application, generated when you create an app in Miro. Cortex XSIAM uses this value to identify your integration with the Miro authorization server.
* **Client Secret:** The confidential secret key for your Miro application. Cortex XSIAM uses the Client ID and Client Secret to verify your application's identity during the OAuth 2.0 workflow.

Perform the following procedures in the order that they appear below.

#### Task 1: Create a Miro App

1. Log in to Miro using your Company Admin credentials.
2. Click the profile icon in the top-right corner and navigate to **Profile**.
3. Select the **Your apps** tab and click **Create new app**.
4. Enter your application details.
5. Check the **Expire user authorization token** checkbox.
6. Click **Create app**.

#### Task 2: Configure Scopes and Retrieve Credentials

1. Under **Redirect URI for OAuth2.0**, enter the Redirect URL provided on the Cortex Miro posture onboarding page.
2. Under **Permissions**, select the following required scopes:
   * `auditlogs:read` — Retrieve audit log data and track changes across companies, teams, and boards.
   * `organizations:teams:read` — Retrieve team details, settings, and team members.
   * `organizations:read` — Retrieve organization settings, plan info, and members.
3.  Copy the generated **Client ID** and **Client Secret** and store them securely.

    > Do not continue to the next step unless you have copied both values. You must provide them to Cortex XSIAM during the onboarding process.

#### Task 3: Connect Miro to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Miro.
4. Under **Recommended**, hover over the new Miro integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Under **Default Capabilities**, select Security Posture, Identity Posture, or both. Click **Next**.
7. Under the **Connection** tab, enter the **Client ID** and **Client Secret** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. Click **Connect**. Cortex XSIAM redirects you to Miro to authorize the integration.
10. Log in with your Miro Company Admin credentials if prompted.
11. Review the requested permissions (`auditlogs:read`, `organizations:teams:read`, `organizations:read`) and click **Allow** to grant access.
12. A confirmation message shows that Miro is successfully connected. Confirm the **Summary** details and click **Save instance**.
