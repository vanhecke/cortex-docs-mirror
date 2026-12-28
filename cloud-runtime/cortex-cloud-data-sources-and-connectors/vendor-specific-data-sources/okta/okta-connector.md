---
description: Use Okta data in Cortex Cloud.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Okta Connector

Secure identity configurations, monitor identity risks, and respond to threats across your Okta environment.

This connector includes the following capabilities and sub-capabilities (if applicable):

*   **Log Collection**: Collects Okta System Log events. This capability is available with any Cortex XSIAM, Cloud Runtime Security with Data Collection add-on, Cloud Posture, Cortex XDR with Data Collection add-on, or Data Security license. Okta System Log events are stored in the `okta_sso_raw` dataset. The connector also delivers the parsing and data model rules for this data, so you don't need to install a content pack. To ingest Okta Advanced Server Access (ASA) events, use the [Okta Automation and Collection](okta-automation-and-collection) connector.

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><h3>Important</h3><p>If you are migrating from the Okta Event Collector, note the following changes:</p><ul><li>The Okta connector stores logs in the <code>okta_sso_raw</code> dataset instead of <code>okta_okta_raw</code>. Update any custom content that references the previous dataset, such as correlation rules, XQL queries, and dashboards.</li><li>Parsing and data model rule updates are delivered through the connector, not through content packs in Marketplace. Monitor the <strong>Data Sources &#x26; Integrations</strong> page to apply content updates.</li></ul></div>
* **Fetch Assets**: Collects Okta organization configuration data for asset and vulnerability analysis. This capability is available with any active Cortex XSIAM, Cortex XDR, Cloud Posture, or Data Security license.
* **Security Posture**: Detect, monitor and alert on settings of your SaaS application. This capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.
  * saas-posture-config-remediation: Help remediate the misconfigured security settings of your SaaS application. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
* **Identity Prevention**: Trigger multi-factor authentication (MFA) challenges for users and anomalous access attempts identified by your Conditional Access Policy. This capability is available with any active Cortex Identity Threat license.

To configure this connector, expand the section below for each capability you want to set up and follow the steps.

<details>

<summary><strong>Log Collection and Fetch Assets</strong></summary>

{% hint style="warning" %}
### Prerequisite

To access Okta, Cortex Cloud requires the following information, which you will specify during the connection process.

* **API Token**: A generated character string that identifies an Okta administrator to the Okta API. SaaS Security requires this API token to authenticate to the API. The token inherits the permissions of the administrator who creates it. Required permissions: For read and write access, the API token must be created by a Super Administrator. For read-only access, the API token can be created by a read-only administrator.
* **Admin Instance URL**: The URL for your administrator console.
* **Unique Domain**: Each Okta connector instance must be configured with a unique Okta domain. You cannot use the same Okta domain across multiple connector instances.
{% endhint %}

### How to configure the Okta connector

#### **Task 1.** Get the Okta domain URL in Okta

1. From the Okta Dashboard, click the down arrow under your name in the top-right corner.
2. Copy the Org URL (for example, `https://example.okta.com`) and save it for the **Okta Domain** field in Cortex Cloud.

#### **Task 2.** Create an API token in Okta

1. Identify the Okta administrator account that you will use to create your API token. The API token inherits the permissions of the administrator who creates it. For read and write access, create the token as a Super Administrator. For read-only access, create the token as a read-only administrator.
2. Using the administrator account that you identified, log in to your Okta administrator console.
3. Identify your administrator instance URL, which appears in the browser's address bar. Your administrator instance URL is your subdomain plus -admin.okta.com (format: https://\<subdomain>-admin.okta.com). Before you continue to the next step, make note of your administrator instance URL. You will provide this information to Cortex Cloud during the onboarding process.
4. In the left navigation pane, select **Security** → **API**.
5. On the API page, select the Tokens tab.
6. Click **Create token**. A dialog opens prompting you to name your token.
7. Specify a name for your token and click **Create token**. Okta generates and displays your token.
8. Copy the generated token and paste it into a text file. Do not continue to the next step unless you have copied the API token. You will provide this token to Cortex Cloud during the onboarding process.

#### **Task 3.** Configure egress in Cortex Gateway

An Account Admin or Instance Administrator must configure egress settings in the Cortex Gateway to allow communication with your Okta domain URL. For more information, see[ Egress Configurations](https://docs-cortex.paloaltonetworks.com/r/Cortex/Cortex-Gateway-Administrator-Guide/Egress-configurations).

1. Log in to the Cortex Gateway with Account Admin or Instance Administrator permissions and click **Permission Management**.
2. From the side menu, select **Egress Configurations**.
3. In the **TENANT** dropdown, select the tenant where you are configuring the Okta instance.
4. Click **+Path** to initiate a new path request.
5. In the **New Path** dialog box, configure the following:
   * **Requester:** In the dropdown, select the requester from the list of users.
   * **Flow:** In the dropdown, select the appropriate data service option for a generic webhook/host out (or Okta if it is explicitly listed).
   *   **Path:** Enter the domain name or host of your Okta instance (for example, [your-company.okta.com](http://your-company.my.salesforce.com)).

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Do not include https:// or trailing slashes. The domain must match the standard Okta domain format.</p></div>
6. Click **Add** to create the path. Once the status of the path shows as **Approved** in the **Egress Configuration** table, Cortex Cloud can successfully authenticate and execute commands against your Okta environment.

#### **Task 4.** Configure the Okta connector in Cortex Cloud

1. Navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Okta.
4. Under **Recommended**, hover over the new Okta integration and click **Add Instance** to launch the configuration wizard.
5.  Set up your Okta instance by following the wizard steps in the following tabs.<br>

    **Capabilities tab**

    1. **Instance name**: Enter a unique name for your instance. Ensure this domain is unique and not already in use by another instance.
    2.  **Select capabilities**: Choose the required instance functionality:

        For users migrating from the **Okta (Deprecated)** collector, Select **Log Collection** to ingest logs and **Fetch Assets** to collect configuration data.

        * **Log Collection**: Collect Okta System Log events for investigation and detection.
        * **Fetch Assets**: Collect Okta organization configuration data for asset and vulnerability analysis.
    3. Click **Next**.

    \
    **Connection tab**\
    Enter credentials to securely authorize the connection.

    1. **Instance URL**: Enter your Okta domain obtained in Task 1.\
       This must be identical to the domain URL defined in the Cortex Gateway egress configuration. You must click **Apply** to proceed.
    2. **API Token**: Enter a generated character string that identifies an Okta administrator to the Okta API and click **Save**.\
       This authentication and authorization approach gives SSPM access to your app instance through an API token that you create.\
       The token will inherit the permissions of the administrator who creates the token.
       * The **Default** option is to enter an **API Token**: The token is a generated character string that identifies an Okta administrator to the Okta API and click **Save**.
       * (For Log Collection) Optionally choose **Select from vault** to select a stored secret **Credential**.\
         You can configure and store secrets under **Settings**→**Configurations**→I**ntegrations**→**Vault Manager**.

    \
    **Configuration tab**

    * **Under Log Collection:**
      * **Event Filter**: Define an Okta API filter expression for collecting data. The default is `filter=eventType eq "user.session.start"`.\
        For Okta information to be weaved into authentication stories, user.authentication.sso events must be collected.

    **Summary tab**

    Confirm the summary and click **Create instance**.

</details>

<details>

<summary><strong>Security Posture</strong></summary>

### How to configure the Okta connector <a href="#how-to-configure-the-aha-connector" id="how-to-configure-the-aha-connector"></a>

To access Okta, Cortex Cloud requires the following information, which you will specify during the connection process.

* **API Token**: A generated character string that identifies an Okta administrator to the Okta API. SaaS Security requires this API token to authenticate to the API. The token inherits the permissions of the administrator who creates it. Required permissions: For read and write access, the API token must be created by a Super Administrator. For read-only access, the API token can be created by a read-only administrator.
* **Admin Instance URL**: The URL for your administrator console.

#### **Task 1:** Create an Okta API Token

1. Identify the Okta administrator account that you will use to create your API token. The API token inherits the permissions of the administrator who creates it. For read and write access, create the token as a Super Administrator. For read-only access, create the token as a read-only administrator.
2. Using the administrator account that you identified, log in to your Okta administrator console.
3. Identify your administrator instance URL, which appears in the browser's address bar. Your administrator instance URL is your subdomain plus -admin.okta.com (format: https://\<subdomain>-admin.okta.com). Before you continue to the next step, make note of your administrator instance URL. You will provide this information to Cortex Cloud during the onboarding process.
4. In the left navigation pane, select **Security > API**.
5. On the API page, select the Tokens tab.
6. Click **Create token**. A dialog opens prompting you to name your token.
7. Specify a name for your token and click **Create token**. Okta generates and displays your token.
8. Copy the generated token and paste it into a text file. Do not continue to the next step unless you have copied the API token. You will provide this token to Cortex Cloud during the onboarding process.

#### **Task 2:** Connect Okta to Cortex Cloud

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Okta.
4. Under **Recommended**, hover over the new Okta integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under **Connection**, enter the API key and personal access token details.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that Okta is successfully connected. Confirm the Summary details and click **Save instance**.

</details>
