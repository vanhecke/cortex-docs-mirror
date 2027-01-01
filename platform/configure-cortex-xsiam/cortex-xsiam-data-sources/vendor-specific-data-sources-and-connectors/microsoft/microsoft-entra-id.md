# Microsoft Entra ID
> Use Microsoft Entra ID data with Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
Other versions: DSPM `../../../../cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-entra-id.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-entra-id, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-entra-id, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-entra-id

Monitor identity risks and secure identity configurations across your Microsoft Entra ID environment.

[shared B0027]

[only XSIAM CLOUD-RT]

* **Identity Posture:** Maintain visibility and control over Microsoft Entra ID identities, including users, groups, roles, and granular permissions. This capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* **Security Posture:** Detect, monitor and alert on settings of your Microsoft Entra ID tenant. This capability is available with any active Cortex, or Cortex Posture Security license, or a Cortex Enterprise license plus the Cloud Posture add-on license.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your Microsoft Entra ID tenant. This sub-capability is available with any active Cortex, or Cortex Posture Security license.

[/only]

[only CLOUD-PM]

* **Identity Posture:** Maintain visibility and control over Microsoft Entra ID identities, including users, groups, roles, and granular permissions. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
* **Security Posture:** Detect, monitor and alert on settings of your Microsoft Entra ID tenant. This capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your Microsoft Entra ID tenant. This connector is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.

[/only]

### How to configure the Microsoft Entra ID data connector

Cortex supports the following Microsoft Entra ID account plans:

* Microsoft Business Premium
* Microsoft Entra ID P1

To access Microsoft Entra ID, Cortex requires the following information, which you will specify during the connection process:

* **Tenant ID**: A globally unique identifier (GUID) for your Microsoft Entra tenant.
* **Client ID**: Cortex accesses the Microsoft Graph API through a Microsoft Entra service principal that represents an application that you create. Microsoft Entra generates the client ID to uniquely identify the application and its associated service principal.
* **Client Secret**: Cortex accesses the Microsoft Graph API through a Microsoft Entra service principal that represents an application that you create. Microsoft Entra generates the client secret, which Cortex uses to authenticate to the service principal.

[shared B0040]

#### **Task 1:** Create and register Your Microsoft Entra application

1. Open a web browser to the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Log in to the administrator account.

Required Permissions: The administrator must be able to grant access to the API scopes required by SaaS Security.

3. From the left navigation pane in the Microsoft Entra admin center, select App registrations.
4. On the App registrations page, select **New application**.
5. On the Register an Application page, complete the following actions:
   1. Specify a name for the application.
   2. Select Accounts in this organizational directory only.
   3. Click **Register**. Microsoft Entra registers your application and displays the details page. Registering the application automatically creates its associated service principal.

#### Task 2: Copy the tenant details

1. Copy the tenant ID and client ID.
2. From the details page for your application, select **Overview**.
3. Copy the client ID from the Application (client) ID field and paste it into a text file.
4. Copy the tenant ID from the Directory (tenant) ID field and paste it into a text file. Do not continue to the next step unless you have copied the client ID and tenant ID. You will provide this information to Cortex during the data connection process.
5. Create and copy the client secret.
6. From the details page for your application, select **Certificates & secrets > Client secrets**.
7. Select New client secret.
8. In the Add a client secret dialog, specify an expiration date for the client secret and click **Add**.
9. Copy the Value of the new client secret and paste it into a text file. Do not continue to the next step unless you have copied the client secret. You will need to provide this information to Cortex during the data connection process.

#### Task 3: Configure API permissions

Configure your application to enable access only to the Microsoft Graph API scopes that Cortex requires.

1. From the details page for your application, select **API permissions**.
2. On the API permissions page, select **Add a permission**.
3. In the Request API permissions dialog, select the **Microsoft Graph API**.
4. Select Application permissions.
5. Select the following API scopes and click Add permissions:
   * AuthenticationContext.Read.All
   * IdentityProvider.Read.All
   * Policy.Read.All
   * RoleManagement.Read.Directory
6. On the API permissions page, verify that all the scopes were added as application permissions.
7. On the API permissions page, select **Grant admin consent** for your organization.

#### **Task 4:** Microsoft Entra ID **to Cortex**

[only XSIAM CLOUD-RT]

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Microsoft Entra ID.
4. Under **Recommended**, hover over the new Microsoft Entra ID integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Under **Select Capabilities**, select Security Posture, Identity Posture, or both.
7. Click **Next**.
8. Under **Connection**, select the Service Principal option, then enter the Client ID, Client Secret, and Tenant ID.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that Microsoft Entra ID is successfully connected. Confirm the Summary details and click **Save instance**.

[/only]

[only CLOUD-PM]

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Microsoft Entra ID.
4. Under **Recommended**, hover over the new Microsoft Entra ID integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under **Connection**, select the Service Principal option, then enter the Client ID, Client Secret, and Tenant ID.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that Microsoft Entra ID is successfully connected. Confirm the Summary details and click **Save instance**.

[/only]
