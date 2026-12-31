# ServiceNow
> Use ServiceNow data for Cortex.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/servicenow/servicenow, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/servicenow/servicenow

Secure configurations, monitor identity risks, and manage agent security across your ServiceNow environment.

[shared B0027]

[only CLOUD-PM]

* **Agent Security Scanning**: This capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, Cortex Cloud Posture Security license, or Cortex XSIAM Enterprise license with Cloud Posture Security license.
  * **agent-activity-scan**: Agent Activity Monitoring. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
*   **Data Collection**: Collects configuration items (CIs) from your ServiceNow CMDB and creates a dataset per selected table. You choose which CMDB tables to collect, and optionally which fields to collect per table. Each sync fetches new and modified items since the last run, keeping datasets current. Items deleted in ServiceNow are removed on the next sync.

[/only]

[only CLOUD-RT]

*   **Data Collection**: Collects configuration items (CIs) from your ServiceNow CMDB and creates a dataset per selected table. You choose which CMDB tables to collect, and optionally which fields to collect per table. Each sync fetches new and modified items since the last run, keeping datasets current. Items deleted in ServiceNow are removed on the next sync.

[/only]

    This capability authenticates with the OAuth 2.0 Client Credentials you configure on the Connection step. This capability is available with any active Cortex Posture Security, or Cortex license.

[only CLOUD-PM]

    * **Asset Enrichment**: Match fetched CIs to Cortex assets and apply their attributes as tags in the format ServiceNow:\<key>:\<value> for filtering, SBAC, and investigation context.
* **Identity Posture**: Maintain visibility and control over ServiceNow identities, including users, groups and roles. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Groups**: Ingest groups from ServiceNow. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Roles**: Ingest roles from ServiceNow. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Users**: Ingest users from ServiceNow. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
* **Security Posture**: Detect, monitor and alert on settings of your SAAS application. This capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license, or Cortex XSIAM Enterprise license with Cloud Posture Security license.
  * **saas-posture-config-remediation**: Help remediate the misconfigured security settings of your SAAS application. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, Cortex Cloud Posture Security license, or Cortex XSIAM Enterprise license with Cloud Posture Security license.

[shared B0025]

****Agent Security****

### How to configure the ServiceNow connector

To access ServiceNow, Cortex Cloud requires the following information, which you will specify during the connection process.

* Instance URL
* Client ID and Client Secret

**Note:**
Ensure you have the necessary administrative privileges in your ServiceNow instance, including the ability to elevate your role to security\_admin to create and manage Access Control Lists (ACLs).

#### **Task 1:** Create an Application Registry

1. **Create a Service User**
   1. Sign in to your ServiceNow instance.
   2. In the search box, start typing and select User Administration > Users > New and enter the following details:
      1. User ID
      2. First name and Last name
      3. Email
   3. Select the Web service access only check box. This is critical as it ensures the user cannot be used for interactive sign-in.
   4. Select the Active check box and **Submit** the new user record.
   5. Select a role for the new user:
      * The role must have read and write permission to the sys\_gen\_ai\_skill\_applicability table.
      * For all other tables, only read permission is required.
      * If necessary, you can create a custom role in ServiceNow with these specific permissions. The read permission will enable Cortex Cloud to scan the ServiceNow AI Platform for agent risks. The write permission to the applicability table will enable you to remediate risky plugins and take agents offline.
2. **Create the Authentication Scope**
   1. Before creating the OAuth 2.0 integration, create a scope that limits Cortex Cloud's access to only the Table API.
   2. Navigate to the Authentication Scopes table (sys\_auth\_scope.list) by using the filter navigator.
   3. Click New to define the authentication scope.
   4. Specify a meaningful Name for your authentication scope, such as SaaS\_Agent\_Security\_Scope or SSPM Agentic Scope.
   5. (Optional) Specify a Description.
   6. Click Submit.

**Note:**
Keep the authentication scope name handy, as it is required when configuring the REST API Auth Scope and OAuth 2.0 integration.

3. **Create the Application Registry** (OAuth Client) Standard Release Instructions:
   1. Log in to ServiceNow as an administrator.
   2. Navigate to the Application Registries page (System OAuth > Application Registry).
   3. Select New > Create an OAuth API endpoint for external clients.
   4. Copy the auto-generated Client ID and Client Secret and keep them handy.
   5. Ensure the following additional details are filled in correctly:
      1. Set the Application to Global.
      2. Ensure it's accessible from all application scopes.
      3. Ensure the Active check box is selected.
   6. OAuth Application User: Enter the user you created in Step 1.
   7. Default grant type: Choose Client Credentials. (Ensure that the system property glide.oauth.inbound.client.credential.grant\_type.enabled is set to true).
   8. Specify your OAuth Scope that you created in Step 2.
   9. Click **Submit**.

#### **Task 2:** Configure egress in Cortex Gateway

You must set up an egress configuration in Cortex Gateway to allow Cortex to send requests to your ServiceNow account. Follow the steps below to configure the Egress path:

1. In Cortex Cloud Posture navigate to Tenant Navigator → Cortex Gateway and sign-in to the Egress Configurations page.
2. Choose the specific TENANT for which you want to create a new path .
3. Click +Path (or Path) .
4. Select the Requester: Choose the appropriate user from the dropdown list .
5. Select the Flow: Choose the relevant data service, in this case, ServiceNow.
6. Enter the Path: Provide the specific domain name, IP address, or resource identifier (like a bucket name) required for that flow . Do not include "HTTP" or "HTTPS" in the path field .
7. Click Add to submit the request .
8. Once submitted, the path is added to the Egress configuration table. An administrator must then approve the request before the outgoing traffic is enabled for that tenant.

#### **Task 3: Connect ServiceNow to Cortex** Cloud

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for ServiceNow.
4. Under **Recommended**, hover over the new ServiceNow and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under **Connection**, enter the Instance ServiceNow URL, Client ID and Client Secret.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that ServiceNow is successfully connected. Confirm the Summary details and click **Save instance**.

[/only]

[only CLOUD-RT]

    * **Asset Enrichment**: Match fetched CIs to Cortex assets and apply their attributes as tags in the format ServiceNow:\<key>:\<value> for filtering, SBAC, and investigation context.
* **Agent Security Scanning**: This capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, Cortex Cloud Posture Security license, or Cortex XSIAM Enterprise license with Cloud Posture Security license.
  * **agent-activity-scan**: Agent Activity Monitoring. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
* **Identity Posture**: Maintain visibility and control over ServiceNow identities, including users, groups and roles. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Groups**: Ingest groups from ServiceNow. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Roles**: Ingest roles from ServiceNow. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Users**: Ingest users from ServiceNow. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
* **Security Posture**: Detect, monitor and alert on settings of your SAAS application. This capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex Cloud Posture Security license, or Cortex XSIAM Enterprise license with Cloud Posture Security license.
  * **saas-posture-config-remediation**: Help remediate the misconfigured security settings of your SAAS application. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, Cortex Cloud Posture Security license, or Cortex XSIAM Enterprise license with Cloud Posture Security license.

[/only]

****Data Collection****

When Cortex begins receiving data, the app automatically creates a ServiceNow CMDB dataset for each table using the format `servicenowv2_cmdb_<table name>_raw`. You can then use XQL Search queries to view the data and create new Correlation Rules.

**Note:**
If you are migrating to the ServiceNow connector, the data will be stored in a different dataset. Legacy datasets typically use a different naming convention; ensure you update any saved XQL queries or correlation rules to point to the new `servicenowv2_cmdb_...` datasets.

You can only configure a single ServiceNow connector for data collection. It is automatically configured to reload the data from the configured tables and replace the existing data every 6 hours. You can always use the Sync Now option to reload the data and replace the existing data whenever you want.

**Asset enrichment**\
When Asset Enrichment is selected, Cortex automatically applies ServiceNow CI attributes as tags to matching records in the asset inventory. This process adds business context from ServiceNow (such as environment classification, cost center, and team ownership) directly to the assets discovered by Cortex. By merging these details, you can search, filter, and group your assets using ServiceNow metadata without leaving the Cortex tenant. For more information, see [ServiceNow Asset Enrichment details](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/servicenow/servicenow/servicenow-asset-enrichment-details.md).

**Warning:**
### Prerequisite

To access ServiceNow, Cortex requires the following information, which you will specify during the connection process.

* Instance URL
* Client ID and Client Secret
* A ServiceNow role with read permission to the CMDB CI tables

### How to configure the ServiceNow connector

#### **Task 1. Create a user in ServiceNow**

1. Create a ServiceNow user with SNOW credentials that include permission to access the tables from ServiceNow CMDB for data collection in Cortex.
   1. Sign in to your ServiceNow instance.
   2. In the search box, start typing and select **User Administration** → **Users** → **New**. Enter the following details:
      * User ID
      * First name and Last name
      * Email
   3. Select the **Web service access only** checkbox. This ensures the user cannot be used for interactive sign-in.
   4. Select the **Active** checkbox and **Submit** the new user record.
   5. Select a role for the new user:
      * The role must have read permission to enable Cortex to read data on the CMDB CI tables.
      * For all other tables, only read permission is required.
2. Record the credentials for this user as you will need them when configuring the ServiceNow connector in Cortex.

#### **Task 2. Create the authentication scope in ServiceNow**

Create a scope that limits Cortex's access to only CMDB tables.

1. Navigate to CMDB by using the filter navigator.
2. Click **New** to define the authentication scope.
3. Specify a meaningful **Name** for your authentication scope.
4. (Optional) Specify a **Description**.
5. Click **Submit**.

#### **Task 3. Configure authentication in ServiceNow**

1. Log in to ServiceNow as an administrator.
2. Navigate to the **Application Registries** page (**System OAuth** → **Application Registry**).
3. Select **New** → **Create an OAuth API endpoint for external clients**.
4. Copy the auto-generated **Client ID** and **Client Secret** and keep them handy.
5. Ensure the following additional details are filled in correctly:
   * Set the **Application** to Global.
   * Ensure it's accessible from all application scopes.
   * Ensure the **Active** check box is selected.
6. **OAuth Application User**: Enter the user you created in Task 1.
7. **Default grant type**: Choose **Client Credentials**. (Ensure that the system property `glide.oauth.inbound.client.credential.grant_type.enabled` is set to true).
8. Specify your OAuth Scope that you created in Task 2.
9. Click **Submit**.

#### **Task 4. Configure egress in Cortex Gateway**

An Account Admin or Instance Administrator must configure egress settings in the Cortex Gateway to allow communication with your ServiceNow domain URL. For more information, see[Egress Configurations](https://docs-cortex.paloaltonetworks.com/r/Cortex/Cortex-Gateway-Administrator-Guide/Egress-configurations).

1. Log in to the Cortex Gateway with Account Admin or Instance Administrator permissions and click **Permission Management**.
2. From the side menu, select **Egress Configurations**.
3. In the **TENANT** dropdown, select the tenant where you are configuring the ServiceNow instance.
4. Click **+Path** to initiate a new path request.
5. In the **New Path** dialog box, configure the following:
   * **Requester**: In the dropdown, select the requester from the list of users.
   * **Flow**: In the dropdown, select the appropriate data service option for a generic webhook/host out (or ServiceNow if it is explicitly listed).
   *   **Path**: Enter the domain name or host of your ServiceNow instance (for example, [your-company.service-now.com](https://your-company.service-now.com)).

### Note
Do not include https:// or trailing slashes. The domain must match the standard ServiceNow domain format.

#### **Task 5. Connect ServiceNow to Cortex**

1. Navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for ServiceNow.
4. Under **Recommended**, hover over the ServiceNow connector and click **Add Instance** to launch the configuration wizard.
5. Set up your ServiceNow instance by following the wizard steps in the following tabs.

**Capabilities tab**\
Configure the following.

1. **Instance name**: Enter a unique name for your instance.
2. Under **Select capabilities**, enable **Data Collection**.\
   You can optionally select **Asset Enrichment**, which matches fetched CIs to Cortex assets and applies their attributes as tags in the format `ServiceNow:<key>:<value>` for filtering, SBAC, and investigation context. For more information, see [ServiceNow Asset enrichment details](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/servicenow/servicenow/servicenow-asset-enrichment-details.md).
3. Click **Next**.

**Connection tab**

Enter credentials to securely authorize the connection.

1.  Enter the **Instance URL**: Enter your SeviceNow domain obtained in Task 1.

### Note
This must be identical to the domain URL defined in the Cortex Gateway egress configuration. You must click Apply to proceed.

2. Enter the OAuth 2.0 credentials and click **Save**.
   * **Client ID**: The OAuth Client ID from your ServiceNow instance.
   * **Client Secret**: The OAuth Client Secret from your ServiceNow instance.
3. Click **Next**.

**Configuration tab**

Configure the following data collection setting:

* **CMDB Tables**: Select the CMDB tables to sync. Only configuration items from these tables will be fetched and matched to Cortex assets. Selecting a parent table automatically includes all inherited subclasses. Any configuration settings (such as field selections or CI filters) applied to a parent table are inherited by all its subclasses unless specifically overridden.\
  You can also include a comma-separated list of up to 30 CI field names that can be fetched from each table you selected. Use the ServiceNow column name (such as name, environment, u\_owning\_team). Fields that don't exist on the table are automatically skipped. If you select a parent table and specify fields, the connector will attempt to fetch those fields from all child tables as well.

**Summary tab**

Confirm the summary and click **Create instance**.

[only CLOUD-PM]

****Security Posture****

[/only]

[only CLOUD-RT]

****Agent Security****

[/only]

### How to configure the ServiceNow connector

[only CLOUD-RT]

To access ServiceNow, Cortex Cloud Runtime Security requires the following information, which you will specify during the connection process.

* Instance URL
* Client ID and Client Secret

**Note:**
Ensure you have the necessary administrative privileges in your ServiceNow instance, including the ability to elevate your role to security\_admin to create and manage Access Control Lists (ACLs).

#### **Task 1:** Create a user in ServiceNow

1. **Create a Service User**
   1. Sign in to your ServiceNow instance.
   2. In the search box, start typing and select User Administration → Users → New.
   3. Enter the following details:
      * User ID
      * First name and Last name
      * Email
   4. Select the Web service access only check box. This is critical as it ensures the user cannot be used for interactive sign-in.
   5. Select the Active check box and **Submit** the new user record.
   6. Select a role for the new user:
      * The role must have read and write permission to the sys\_gen\_ai\_skill\_applicability table.
      * For all other tables, only read permission is required.
      * If necessary, you can create a custom role in ServiceNow with these specific permissions. The read permission will enable Cortex Cloud Runtime Security to scan the ServiceNow AI Platform for agent risks. The write permission to the applicability table will enable you to remediate risky plugins and take agents offline.
2. **Create the Authentication Scope**
   1. Before creating the OAuth 2.0 integration, create a scope that limits Cortex Cloud Runtime Security's access to only the Table API.
   2. Navigate to the Authentication Scopes table (sys\_auth\_scope.list) by using the filter navigator.
   3. Click New to define the authentication scope.
   4. Specify a meaningful Name for your authentication scope, such as SaaS\_Agent\_Security\_Scope or SSPM Agentic Scope.
   5. (Optional) Specify a Description.
   6. Click Submit.

**Note:**
Keep the authentication scope name handy, as it is required when configuring the REST API Auth Scope and OAuth 2.0 integration.

3. **Create the Application Registry** (OAuth Client) Standard Release Instructions:
   1. Log in to ServiceNow as an administrator.
   2. Navigate to the Application Registries page (System OAuth → Application Registry).
   3. Select New → Create an OAuth API endpoint for external clients.
   4. Copy the auto-generated Client ID and Client Secret and keep them handy.
   5. Ensure the following additional details are filled in correctly:
      1. Set the Application to Global.
      2. Ensure it's accessible from all application scopes.
      3. Ensure the Active check box is selected.
   6. OAuth Application User: Enter the user you created in Step 1.
   7. Default grant type: Choose Client Credentials. (Ensure that the system property glide.oauth.inbound.client.credential.grant\_type.enabled is set to true).
   8. Specify your OAuth Scope that you created in Step 2.
   9. Click **Submit**.

#### **Task 2: Connect ServiceNow to Cortex Cloud Runtime Security**

1. In Cortex Cloud Runtime Security, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for ServiceNow.
4. Under **Recommended**, hover over the new ServiceNow and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under **Connection**, enter the Instance ServiceNow URL, Client ID and Client Secret.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that ServiceNow is successfully connected. Confirm the Summary details and click **Save instance**.

****Security Posture and Identity Posture****

### How to configure the ServiceNow connector

[/only]

Cortex connects to ServiceNow using OAuth 2.0 authorization. Before connecting, you register an OAuth 2.0 application in ServiceNow. Cortex then redirects you to ServiceNow to log in and grant access.

[only CLOUD-PM]

To access ServiceNow, CortexCloud requires the following information, which you will specify during the connection process:

[/only]

[only CLOUD-RT]

To access ServiceNow, Cortex Cloud Runtime Security requires the following information, which you will specify during the connection process:

[/only]

* **Instance URL**: The unique URL for your ServiceNow instance.
* **Client ID**: Generated by ServiceNow to uniquely identify your OAuth 2.0 application.
* **Client Secret**: Generated by ServiceNow; used by Cortex to authenticate to the OAuth 2.0 application.

#### **Task 1: Create an authentication scope in ServiceNow**

By default, an OAuth token grants full access to all REST APIs the ServiceNow account can access. Create an authentication scope to limit Cortex access to the Table API only.

1. Log in to ServiceNow as an administrator.
2. Verify that the REST API Auth Scope plugin (com.glide.rest.auth.scope) is activated. Navigate to System Definition > Plugins and search for the plugin. If it is not installed, follow the [ServiceNow documentation to activate it](https://www.servicenow.com/docs/bundle/xanadu-platform-security/page/administer/security/task/activate-rest-api-auth-scope.html).
3. Create the authentication scope:
4. Navigate to the Authentication Scopes table (sys\_auth\_scope.list) using the filter navigator.
5. Click **New**.
6. Enter a Name for the scope — for example, SaaS-Security-Connector. Optionally add a Description. Record this name. You will need it when configuring the REST API Auth Scope and the OAuth 2.0 application.
7. Click **Submit**.
8. Create a REST API Auth Scope and link it to your authentication scope:
   1. Navigate to System Web Services > API Auth Scopes > REST API Auth Scope.
   2. Click **New**.
   3. Enter a Name for the REST API Auth Scope.
   4. From the REST API list, select Table API.
   5. Configure the access level:
      * Read-only access (configuration scans, account scans, third-party plugin scans; no automated remediation): Deselect Apply auth scope to all http methods in this API, then set HTTP Method to GET.
      * Read and write access (scans plus automated remediation): Select Apply auth scope to all http methods in this API.
      * In the Auth Scope field, enter the name of the authentication scope you created.
   6. Click Submit.

#### **Task 2: Create an OAuth 2.0 application in ServiceNow**

1. Log in to ServiceNow as an administrator.
2. Navigate to System OAuth > Application Registry.
3. Click **New** and select Create an OAuth API endpoint for external clients.
4. Fill in the application details:
   * Redirect URL — Enter the redirect URL you copied from Cortex. If you also want to enable ticketing, add the ticketing redirect URL separated by a comma.
   * Auth Scopes — Add the authentication scope you created in Step 1.
   * If the form includes an Enforce Token Restrictions checkbox, make sure it is not selected.
   * Click Submit.
5. ServiceNow registers the application and displays it in the Application Registries list.
6. Open your OAuth 2.0 application and copy the Client ID and Client Secret to a text file. Do not proceed until you have copied both values. You must provide them during onboarding.

#### **Task 3: Verify ServiceNow table access**

Cortex must be able to access the following ServiceNow tables via the REST Table API:

sys\_plugins, sys\_properties, sys\_scope, sys\_user, sys\_user\_has\_role, sys\_user\_role, oauth\_entity, oauth\_credential, v\_plugin, sys\_db\_object, pwd\_reset\_request

For each table:

1. Navigate to System Definition > Tables.
2. Locate the table record and click its name to open it.
3. Select the Application Access tab.
4. Verify that Allow access to this table via web services is selected. If not, select it and click **Update**.

#### **Task 4: Connect ServiceNow to Cortex** Cloud

[only CLOUD-PM]

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for ServiceNow.
4. Under **Recommended**, hover over the new ServiceNow and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under **Connection**, enter the Instance ServiceNow URL, Client ID and Client Secret.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that ServiceNow is successfully connected. Confirm the Summary details and click **Save instance**.

[/only]

[only CLOUD-RT]

1. In Cortex Cloud Runtime Security, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for ServiceNow.
4. Under **Recommended**, hover over the new ServiceNow and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Under **Select Capabilities**, select Security Posture, Identity Posture, or both.
7. Click **Next**.
8. Under **Connection**, enter the Instance ServiceNow URL, Client ID and Client Secret.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that ServiceNow is successfully connected. Confirm the Summary details and click **Save instance**.

[/only]
