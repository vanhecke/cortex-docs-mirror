# Docusign

Path: Cortex Cloud Runtime Security > Cortex Cloud Data Sources and Connectors > Vendor-specific data sources and connectors > Docusign
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docusign
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docusign
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Use DocuSign data with Cortex Cloud Runtime Security.

This connector requires either:

* A Cortex XSIAM Enterprise license plus the Cloud Posture add-on license, or
* A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

This connector includes the following capabilities and sub-capabilities (if applicable):

**SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.

**saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

**Identity Posture:** Maintain visibility and control over DocuSign identities, including users, groups, roles, and privileges.

### How to configure the DocuSign connector

To access DocuSign, Cortex Cloud Runtime Security requires the following information, which you will specify during the connection process.

* **Integration Key (Client ID):** A unique identifier generated when you create a DocuSign OAuth application. Cortex Cloud Runtime Security uses this value to identify your integration.
* **Secret Key:** A client secret generated within your DocuSign OAuth application. Cortex Cloud Runtime Security uses the Integration Key and Secret Key to authenticate to the DocuSign API.

Perform the following procedures in the order that they appear below.

#### Task 1: Create a DocuSign OAuth Application

1. Navigate to the DocuSign Apps and Keys page at [https://apps.docusign.com/dev-console/integrations](https://apps.docusign.com/dev-console/integrations) and log in using your DocuSign account.
2. Click **Add** to create a new integration.
3. In the **Add New Integration** dialog:
   * Enter a name for the integration.
   * Click **Create**.
4. Under **Integration Type**, select **Private Custom Integration**.
5.  Click **Save**. Then scroll to the top of the page.

    > The application is initially created in Demo mode. To use the integration in a production environment, click **Submit** to submit the application for review.
6. Wait for the application to be approved. Once approved, click **Switch to Production**.
7.  Copy the **Client ID** and store it securely.

    > Do not continue to the next step unless you have copied the Client ID. You must provide this value to Cortex Cloud Runtime Security during the onboarding process.
8. Copy the **Base URI**. Ensure that this URI is allowed in the Cortex Gateway configuration so that SSPM can communicate with the required DocuSign endpoint.
9.  Scroll down to the **Authentication** section and create a new **Client Secret**. Copy the generated secret and store it securely along with the Client ID.

    > Do not continue to the next step unless you have copied the Client Secret. You must provide this value to Cortex Cloud Runtime Security during the onboarding process.
10. Scroll down to the **Additional Settings** section and add the following URLs under **Redirect URIs**:
    * `<url-1>`
    * `<url-2>`
11. Scroll down to the **Allow HTTP Methods** section and select **GET**.
12. Click **Save** to save the integration configuration.

#### Task 2: Connect DocuSign to Cortex Cloud Runtime Security

1. In Cortex Cloud Runtime Security, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for DocuSign.
4. Under **Recommended**, hover over the new DocuSign integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Under **Default Capabilities**, select Security Posture, Identity Posture, or both. Click **Next**.
7. Under the **Connection** tab, enter the **Integration Key (Client ID)** and **Secret Key** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that DocuSign is successfully connected. Confirm the **Summary** details and click **Save instance**.
