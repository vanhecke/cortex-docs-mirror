---
description: Use Okta data in Cortex AgentiX.
tags:
  - cortex-agentix
---

# Okta connector

Secure identity configurations, monitor identity risks, and respond to threats across your Okta environment.

This connector includes the following capabilities and sub-capabilities (if applicable):

*   **Automation and Remediation**: Runs automated user, group, zone, and application actions against your Okta organization (create, update, enable, and disable users, manage group and application assignments, and network zones) using the Okta v2 and Okta IAM content pack commands. This capability is available with any active Cortex XSIAM or Cortex AgentiX license.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>The <strong>Okta - Automation and Collection</strong> connector remains fully supported and available to use as an additional option to the Okta connector.</p></div>

To configure this connector, expand the section below and follow the steps.

<details>

<summary><strong>Automation and Remediation</strong></summary>

{% hint style="warning" %}
### Prerequisite

To access Okta, Cortex AgentiX requires the following information, which you will specify during the connection process.

* **API Token**: A generated character string that identifies an Okta administrator to the Okta API. SaaS Security requires this API token to authenticate to the API. The token inherits the permissions of the administrator who creates it. Required permissions: For read and write access, the API token must be created by a Super Administrator. For read-only access, the API token can be created by a read-only administrator.
* **Admin Instance URL**: The URL for your administrator console.
* **Unique Domain**: Each Okta connector instance must be configured with a unique Okta domain. You cannot use the same Okta domain across multiple connector instances.
{% endhint %}

### How to configure the Okta connector

#### **Task 1.** Get the Okta domain URL in Okta

1. From the Okta Dashboard, click the down arrow under your name in the top-right corner.
2. Copy the Org URL (for example, `https://example.okta.com`) and save it for the **Okta Domain** field in Cortex AgentiX.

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

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>API tokens inherit the permissions of the administrator account that creates them.</p></div>
9. Copy the **Client ID** and **Key ID** (kid).

**Create an Okta API token**

1. Sign in to Okta as an administrator.
2. Select **Security** → **API** → **Tokens**, and click **Create token**.
3. Set the following parameters:
   * **Token Name**: Specify a name for tracking API calls.
   * **Origin**: Select **Any IP**.
4.  Click **Create token**. You may need to login again using your MFA credentials.\
    Your token is successfully created.

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><h3><strong>Important</strong></h3><p>Copy the <strong>Token Value</strong> and record it immediately. You will need this for the <strong>TOKEN</strong> field in Cortex AgentiX. Once you click <strong>Ok, got it</strong>, you cannot access the token again.</p></div>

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
6. Click **Add** to create the path. Once the status of the path shows as **Approved** in the **Egress Configuration** table, Cortex AgentiX can successfully authenticate and execute commands against your Okta environment.

#### **Task 4.** Configure the Okta connector in Cortex AgentiX

1. Navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Okta.
4. Under **Recommended**, hover over the new Okta integration and click **Add Instance** to launch the configuration wizard.
5.  Set up your Okta instance by following the wizard steps in the following tabs.<br>

    **Capabilities tab**

    1. **Instance name**: Enter a unique name for your instance. Ensure this domain is unique and not already in use by another instance.
    2. **Select capabilities**: Choose the required instance functionality:
       * **Automation and Remediation**: Run automated user, group, zone, and application actions against your Okta organization (create, update, enable, and disable users, manage group and application assignments, and network zones) using the Okta v2 and Okta IAM commands.
    3. Click **Next**.

    \
    **Connection tab**\
    Enter credentials to securely authorize the connection.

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

    \
    **Configuration tab**

    * **Under Automation and remediation:**
      * **Allow creating users, Allow updating users, Allow enabling users, and Allow disabling users**: Toggle these specific user permissions on or off. You can also choose to automatically create a user if they are not found during an update command.
      * **Integration Log Level**: Possible values are Off (default), Debug, and Verbose.

    **Summary tab**

    Confirm the summary and click **Create instance**.

</details>
