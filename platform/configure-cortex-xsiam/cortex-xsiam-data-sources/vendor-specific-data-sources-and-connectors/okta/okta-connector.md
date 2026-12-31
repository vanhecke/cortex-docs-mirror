# Okta connector
> Use Okta data in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/okta/okta-connector, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/okta/okta-connector, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/okta/okta-connector, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/okta/okta-connector, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/okta/okta-connector

Secure identity configurations, monitor identity risks, and respond to threats across your Okta environment.

[shared B0027]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

*   **Log Collection**: Collects Okta System Log events. This capability is available with any Cortex, Cloud Runtime Security with Data Collection add-on, Cloud Posture, Cortex with Data Collection add-on, or Data Security license. Okta System Log events are stored in the `okta_sso_raw` dataset. The connector also delivers the parsing and data model rules for this data, so you don't need to install a content pack. To ingest Okta Advanced Server Access (ASA) events, use the [Okta Automation and Collection](okta-automation-and-collection.md) connector.

### Important
If you are migrating from the Okta Event Collector, note the following changes:

- The Okta connector stores logs in the `okta_sso_raw` dataset instead of `okta_okta_raw`. Update any custom content that references the previous dataset, such as correlation rules, XQL queries, and dashboards.

- Parsing and data model rule updates are delivered through the connector, not through content packs in Marketplace. Monitor the **Data Sources &#x26; Integrations** page to apply content updates.

[/only]

[only XSIAM]

* **Fetch Assets**: Collects Okta organization configuration data for asset and vulnerability analysis. This capability is available with any active Cortex XSIAM, Cloud Posture, or Data Security license.
* **Security Posture**: Detect, monitor and alert on settings of your SaaS application. This capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.
  * saas-posture-config-remediation: Help remediate the misconfigured security settings of your SaaS application. This sub-capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
* **Identity Prevention**: Trigger multi-factor authentication (MFA) challenges for users and anomalous access attempts identified by your Conditional Access Policy. This capability is available with any active Cortex Identity Threat license.
*   **Automation and Remediation**: Runs automated user, group, zone, and application actions against your Okta organization (create, update, enable, and disable users, manage group and application assignments, and network zones) using the Okta v2 and Okta IAM content pack commands. This capability is available with any active Cortex XSIAM or Cortex AgentiX license.

[/only]

[only AGENTIX]

*   **Automation and Remediation**: Runs automated user, group, zone, and application actions against your Okta organization (create, update, enable, and disable users, manage group and application assignments, and network zones) using the Okta v2 and Okta IAM content pack commands. This capability is available with any active Cortex XSIAM or Cortex AgentiX license.

[/only]

[only XSIAM AGENTIX]

### Note
The **Okta - Automation and Collection** connector remains fully supported and available to use as an additional option to the Okta connector.

[/only]

[only CLOUD-PM]

* **Fetch Assets**: Collects Okta organization configuration data for asset and vulnerability analysis. This capability is available with any active Cortex XSIAM, Cortex XDR, Cloud Posture, or Data Security license.
* **Security Posture**: Detect, monitor and alert on settings of your SaaS application. This capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.
  * saas-posture-config-remediation: Help remediate the misconfigured security settings of your SaaS application. This sub-capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.
* **Identity Prevention**: Trigger multi-factor authentication (MFA) challenges for users and anomalous access attempts identified by your Conditional Access Policy. This capability is available with any active Cortex Identity Threat license.

[/only]

[only CLOUD-RT]

* **Fetch Assets**: Collects Okta organization configuration data for asset and vulnerability analysis. This capability is available with any active Cortex XSIAM, Cortex XDR, Cloud Posture, or Data Security license.
* **Security Posture**: Detect, monitor and alert on settings of your SaaS application. This capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.
  * saas-posture-config-remediation: Help remediate the misconfigured security settings of your SaaS application. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
* **Identity Prevention**: Trigger multi-factor authentication (MFA) challenges for users and anomalous access attempts identified by your Conditional Access Policy. This capability is available with any active Cortex Identity Threat license.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

To configure this connector, expand the section below for each capability you want to set up and follow the steps.

[/only]

[only XSIAM]

****Log Collection, Fetch Assets, and Automation and Remediation****

[/only]

[only XDR]

****Log Collection****

[/only]

[only CLOUD-PM CLOUD-RT]

****Log Collection and Fetch Assets****

[/only]

[only AGENTIX]

To configure this connector, expand the section below and follow the steps.

****Automation and Remediation****

[/only]

**Warning:**
### Prerequisite

To access Okta, Cortex requires the following information, which you will specify during the connection process.

* **API Token**: A generated character string that identifies an Okta administrator to the Okta API. SaaS Security requires this API token to authenticate to the API. The token inherits the permissions of the administrator who creates it. Required permissions: For read and write access, the API token must be created by a Super Administrator. For read-only access, the API token can be created by a read-only administrator.
* **Admin Instance URL**: The URL for your administrator console.
* **Unique Domain**: Each Okta connector instance must be configured with a unique Okta domain. You cannot use the same Okta domain across multiple connector instances.

### How to configure the Okta connector

#### **Task 1.** Get the Okta domain URL in Okta

1. From the Okta Dashboard, click the down arrow under your name in the top-right corner.
2. Copy the Org URL (for example, `https://example.okta.com`) and save it for the **Okta Domain** field in Cortex.

[only XSIAM AGENTIX]

#### **Task 2.** Configure authentication in Okta

In the Okta console, configure OAuth 2.0 for a more secure integration for the Automation and Remediation capability, or create an Okta API token for a standard token.

**Automation and Remediation only: Configure OAuth 2.0 (recommended)**

1. In the Okta Admin console, go to **Applications** → **Applications** → **Create App Integration**.
2. Select **API Services** and click **Next.** Name the app and click **Save**.
3. Under **General** → **Client Credentials**, select **Public key / Private key**.
4. In the **Public Keys** section, click **Add Key** → **Generate new key**.
5. Copy the generated Private Key (PEM format) and save it safely. Click **Save**.
6. Under **General Settings**, uncheck **Require Demonstrating Proof of Possession (DPoP)** and ensure **Client Credentials** is selected.
7. In the **Okta API Scopes** tab, grant the required scopes for your capabilities.\
   For Automation and Remediation, grant the following scopes:
   * `okta.apps.manage`
   * `okta.apps.read`
   * `okta.groups.manage`
   * `okta.groups.read`
   * `okta.logs.read`
   * `okta.networkZones.manage`
   * `okta.networkZones.read`
   * `okta.sessions.manage`
   * `okta.sessions.read`
   * `okta.users.manage`
   * `okta.users.read`
8.  In the **Admin roles** tab, click **Edit assignments**, select **Super Administrator**, and click **Save changes**.

### Note
API tokens inherit the permissions of the administrator account that creates them.

9. Copy the **Client ID** and **Key ID** (kid).

**Create an Okta API token**

1. Sign in to Okta as an administrator.
2. Select **Security** → **API** → **Tokens**, and click **Create token**.
3. Set the following parameters:
   * **Token Name**: Specify a name for tracking API calls.
   * **Origin**: Select **Any IP**.
4.  Click **Create token**. You may need to login again using your MFA credentials.\
    Your token is successfully created.

### **Important**
Copy the **Token Value** and record it immediately. You will need this for the **TOKEN** field in Cortex. Once you click **Ok, got it**, you cannot access the token again.

[/only]

[only XDR CLOUD-RT]

#### **Task 2.** Create an API token in Okta

[/only]

[only CLOUD-PM]

#### **Task 2.** Create an Okta API token

[/only]

[only XDR CLOUD-PM CLOUD-RT]

1. Identify the Okta administrator account that you will use to create your API token. The API token inherits the permissions of the administrator who creates it. For read and write access, create the token as a Super Administrator. For read-only access, create the token as a read-only administrator.
2. Using the administrator account that you identified, log in to your Okta administrator console.
3. Identify your administrator instance URL, which appears in the browser's address bar. Your administrator instance URL is your subdomain plus -admin.okta.com (format: https://\<subdomain>-admin.okta.com). Before you continue to the next step, make note of your administrator instance URL. You will provide this information to Cortex during the onboarding process.
4. In the left navigation pane, select **Security** → **API**.
5. On the API page, select the Tokens tab.
6. Click **Create token**. A dialog opens prompting you to name your token.
7. Specify a name for your token and click **Create token**. Okta generates and displays your token.
8. Copy the generated token and paste it into a text file. Do not continue to the next step unless you have copied the API token. You will provide this token to Cortex during the onboarding process.

[/only]

#### **Task 3.** Configure egress in Cortex Gateway

An Account Admin or Instance Administrator must configure egress settings in the Cortex Gateway to allow communication with your Okta domain URL. For more information, see[Egress Configurations](../../../../../reference/gateway/egress-configurations.md).

1. Log in to the Cortex Gateway with Account Admin or Instance Administrator permissions and click **Permission Management**.
2. From the side menu, select **Egress Configurations**.
3. In the **TENANT** dropdown, select the tenant where you are configuring the Okta instance.
4. Click **+Path** to initiate a new path request.
5. In the **New Path** dialog box, configure the following:
   * **Requester:** In the dropdown, select the requester from the list of users.
   * **Flow:** In the dropdown, select the appropriate data service option for a generic webhook/host out (or Okta if it is explicitly listed).
   *   **Path:** Enter the domain name or host of your Okta instance (for example, [your-company.okta.com](http://your-company.my.salesforce.com)).

### Note
Do not include https:// or trailing slashes. The domain must match the standard Okta domain format.

6. Click **Add** to create the path. Once the status of the path shows as **Approved** in the **Egress Configuration** table, Cortex can successfully authenticate and execute commands against your Okta environment.

#### **Task 4.** Configure the Okta connector in Cortex

1. Navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Okta.
4. Under **Recommended**, hover over the new Okta integration and click **Add Instance** to launch the configuration wizard.
5.  Set up your Okta instance by following the wizard steps in the following tabs.

    **Capabilities tab**

[only XSIAM CLOUD-PM CLOUD-RT]

    1. **Instance name**: Enter a unique name for your instance. Ensure this domain is unique and not already in use by another instance.
    2.  **Select capabilities**: Choose the required instance functionality:

        For users migrating from the **Okta (Deprecated)** collector, Select **Log Collection** to ingest logs and **Fetch Assets** to collect configuration data.

[/only]

[only XSIAM]

        * **Log Collection**: Collect Okta System Log events for investigation and detection.
        * **Fetch Assets**: Collect Okta organization configuration data for asset and vulnerability analysis.
        * **Automation and Remediation**: Run automated user, group, zone, and application actions against your Okta organization (create, update, enable, and disable users, manage group and application assignments, and network zones) using the Okta v2 and Okta IAM commands.
    3. Click **Next**.

[/only]

[only XDR]

    1. **Instance name**: Enter a unique name for your instance. Ensure this domain is unique and not already in use by another instance.
    2. **Select capabilities**: Choose the required instance functionality:
       * **Log Collection** (selected by default): Collect Okta System Log events for investigation and detection.
    3. Click **Next**.

[/only]

[only CLOUD-PM CLOUD-RT]

        * **Log Collection**: Collect Okta System Log events for investigation and detection.
        * **Fetch Assets**: Collect Okta organization configuration data for asset and vulnerability analysis.
    3. Click **Next**.

[/only]

[only AGENTIX]

    1. **Instance name**: Enter a unique name for your instance. Ensure this domain is unique and not already in use by another instance.
    2. **Select capabilities**: Choose the required instance functionality:
       * **Automation and Remediation**: Run automated user, group, zone, and application actions against your Okta organization (create, update, enable, and disable users, manage group and application assignments, and network zones) using the Okta v2 and Okta IAM commands.
    3. Click **Next**.

[/only]

    \
    **Connection tab**\
    Enter credentials to securely authorize the connection.

[only XSIAM]

    1. **Instance URL**: Enter your Okta domain obtained in Task 1.\
       This must be identical to the domain URL defined in the Cortex Gateway egress configuration. You must click **Apply** to proceed.
    2. (Automation and Remediation) **Engine**: If **Engine** or **Engine Group** is selected, choose the specific engine or engine group from the dropdown.
    3. (Automation and Remediation) **Advanced settings**
       * **Use system proxy settings**: This checkbox is read-only by default. It is dynamically unlocked and editable only after an **Engine** or **Engine Group** is selected, as outbound traffic is routed through the engine.
       * **Trust any certificate (not secure)**: Toggle this checkbox if you need to bypass certificate verification (not recommended for production).
    4. **Set your preferred authentication setup**:\
       (For Automation and Remediation) Select **Recommended** to use the suggested authentication method for all selected capabilities. Select **Advanced** to configure the API token separately for each capability.
       * **OAuth 2.0**: Enter the **Client ID**, **Key ID**, paste the **Private Key** and click **Save**.\
         This option is available as the **Recommended** option only when the **Automation and Remediation** capability is selected.
       * Use an API token: This authentication and authorization approach gives SSPM access to your app instance through an API token that you create. Relevant for **Log Collection**, **Fetch Assets**, and **Automation and Remediation** (Advanced) capabilities.\
         The token will inherit the permissions of the administrator who creates the token.
         * The **Default** option is to enter an **API Token**: The token is a generated character string that identifies an Okta administrator to the Okta API and click **Save**.
         * (For Log Collection) Optionally choose **Select from vault** to select a stored secret **Credential**.\
           You can configure and store secrets under **Settings**→**Configurations**→I**ntegrations**→**Vault Manager**.

[/only]

[only XDR]

    1. **Instance URL**: Enter your Okta domain obtained in Task 1.\
       This must be identical to the domain URL defined in the Cortex Gateway egress configuration. You must click **Apply** to proceed.
    2. **API Token**: Enter a generated character string that identifies an Okta administrator to the Okta API and click **Save**.\
       This authentication and authorization approach gives SSPM access to your app instance through an API token that you create.\
       The token will inherit the permissions of the administrator who creates the token.
       * The **Default** option is to enter an **API Token**: The token is a generated character string that identifies an Okta administrator to the Okta API and click **Save**.
       * Optionally choose **Select from vault** to select a stored secret **Credential**.\
         You can configure and store secrets under **Settings**→**Configurations**→I**ntegrations**→**Vault Manager**.

[/only]

[only CLOUD-PM CLOUD-RT]

    1. **Instance URL**: Enter your Okta domain obtained in Task 1.\
       This must be identical to the domain URL defined in the Cortex Gateway egress configuration. You must click **Apply** to proceed.
    2. **API Token**: Enter a generated character string that identifies an Okta administrator to the Okta API and click **Save**.\
       This authentication and authorization approach gives SSPM access to your app instance through an API token that you create.\
       The token will inherit the permissions of the administrator who creates the token.
       * The **Default** option is to enter an **API Token**: The token is a generated character string that identifies an Okta administrator to the Okta API and click **Save**.
       * (For Log Collection) Optionally choose **Select from vault** to select a stored secret **Credential**.\
         You can configure and store secrets under **Settings**→**Configurations**→I**ntegrations**→**Vault Manager**.

[/only]

[only AGENTIX]

    1. **Instance URL**: Enter your Okta domain obtained in Task 1.\
       This must be identical to the domain URL defined in the Cortex Gateway egress configuration. You must click **Apply** to proceed.
    2. **Engine**: If **Engine** or **Engine Group** is selected, choose the specific engine or engine group from the dropdown.
    3. **Advanced settings**
       * **Use system proxy settings**: This checkbox is read-only by default. It is dynamically unlocked and editable only after an **Engine** or **Engine Group** is selected, as outbound traffic is routed through the engine.
       * **Trust any certificate (not secure)**: Toggle this checkbox if you need to bypass certificate verification (not recommended for production).
    4. **Set your preferred authentication setup**:\
       Select **Recommended** to use the suggested authentication method for all selected capabilities. Select **Advanced** to configure the API token separately for each capability.
       * **OAuth 2.0**: Enter the **Client ID**, **Key ID**, paste the **Private Key** and click **Save**.\
         This option is available as the **Recommended** option only when the **Automation and Remediation** capability is selected.
       * **API Token**: Enter a generated character string that identifies an Okta administrator to the Okta API and click **Save**.\
         This authentication and authorization approach gives SSPM access to your app instance through an API token that you create. Relevant for **Log Collection**, **Fetch Assets**, and **Automation and Remediation** (Advanced) capabilities.\
         The token will inherit the permissions of the administrator who creates the token.

[/only]

    \
    **Configuration tab**

[only XSIAM]

    * **Under Log Collection:**
      * **Event Filter**: Define an Okta API filter expression for collecting data. The default is `filter=eventType eq "user.session.start"`.\
        For Okta information to be weaved into authentication stories, user.authentication.sso events must be collected.
    * **Under Automation and remediation:**
      * **Allow creating users, Allow updating users, Allow enabling users, and Allow disabling users**: Toggle these specific user permissions on or off. You can also choose to automatically create a user if they are not found during an update command.
      * **Integration Log Level**: Possible values are Off (default), Debug, and Verbose.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

    * **Under Log Collection:**
      * **Event Filter**: Define an Okta API filter expression for collecting data. The default is `filter=eventType eq "user.session.start"`.\
        For Okta information to be weaved into authentication stories, user.authentication.sso events must be collected.

[/only]

[only AGENTIX]

    * **Under Automation and remediation:**
      * **Allow creating users, Allow updating users, Allow enabling users, and Allow disabling users**: Toggle these specific user permissions on or off. You can also choose to automatically create a user if they are not found during an update command.
      * **Integration Log Level**: Possible values are Off (default), Debug, and Verbose.

[/only]

    **Summary tab**

    Confirm the summary and click **Create instance**.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

****Security Posture****

### How to configure the Okta connector

To access Okta, Cortex requires the following information, which you will specify during the connection process.

* **API Token**: A generated character string that identifies an Okta administrator to the Okta API. SaaS Security requires this API token to authenticate to the API. The token inherits the permissions of the administrator who creates it. Required permissions: For read and write access, the API token must be created by a Super Administrator. For read-only access, the API token can be created by a read-only administrator.
* **Admin Instance URL**: The URL for your administrator console.

#### **Task 1:** Create an Okta API Token

1. Identify the Okta administrator account that you will use to create your API token. The API token inherits the permissions of the administrator who creates it. For read and write access, create the token as a Super Administrator. For read-only access, create the token as a read-only administrator.
2. Using the administrator account that you identified, log in to your Okta administrator console.
3. Identify your administrator instance URL, which appears in the browser's address bar. Your administrator instance URL is your subdomain plus -admin.okta.com (format: https://\<subdomain>-admin.okta.com). Before you continue to the next step, make note of your administrator instance URL. You will provide this information to Cortex during the onboarding process.
4. In the left navigation pane, select **Security > API**.
5. On the API page, select the Tokens tab.
6. Click **Create token**. A dialog opens prompting you to name your token.
7. Specify a name for your token and click **Create token**. Okta generates and displays your token.
8. Copy the generated token and paste it into a text file. Do not continue to the next step unless you have copied the API token. You will provide this token to Cortex during the onboarding process.

#### **Task 2:** Connect Okta to Cortex

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Okta.
4. Under **Recommended**, hover over the new Okta integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under **Connection**, enter the API key and personal access token details.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that Okta is successfully connected. Confirm the Summary details and click **Save instance**.

[/only]
