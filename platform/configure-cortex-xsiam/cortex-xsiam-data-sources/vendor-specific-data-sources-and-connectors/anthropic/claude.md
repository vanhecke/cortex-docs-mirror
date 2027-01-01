# Claude
> Use Claude with Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/anthropic/claude, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/anthropic/claude, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/anthropic/claude, data-security-documentation/cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/anthropic/claude

[only XSIAM CLOUD-PM CLOUD-RT]

The capabilities and sub-capabilities listed for this connector are available with any active Cortex Posture Security, Cortex license, or Cortex Enterprise license with Cloud Posture Security license.

Scan sensitive content and monitor data security risks for Anthropic Claude AI.

[/only]

[only DSPM]

The capabilities and sub-capabilities listed for this connector are available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.

Scan sensitive content and monitor data security risks in Anthropic Claude AI.

[/only]

[shared B0027]

[only XSIAM CLOUD-PM CLOUD-RT]

* **Data Security:** Scan and protect data across the Claude service
* **Identity Posture:** Maintain visibility and control over Claude identities, including users, groups, roles, and granular permissions.
* **Agent Security Scanning**

[/only]

[only DSPM]

* **Data Security:** Scan and protect data across the Claude service.
* **Identity Posture:** Maintain visibility and control over Claude identities, including users, groups, roles, and granular permissions.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

All Anthropic Claude content is **Restricted** and it can be shared **Organization-Wide.**

To configure this connector, follow these steps:

**Warning:**
**Prerequisite**

**RBAC permissions**: Requires **View/Edit** permissions for **Log Collections**, **Data Sources**, and **Integrations** (under **Configurations> Data Collections**).

[/only]

[only XSIAM CLOUD-PM CLOUD-RT]

**Agent Security**

### How to configure the Anthropic Claude connector

Cortex supports Anthropic Claude Enterprise plan accounts with Compliance API access explicitly enabled by Anthropic. You must generate a Compliance Access Key through the Claude Enterprise chat interface at [claude.ai](https://claude.ai) — not through the standard Claude Console.

> **Important:** Compliance Access Key scopes are immutable. To modify permissions after key creation, you must provision a new key.

To access Anthropic Claude, Cortex requires the following information, which you will specify during the connection process.

* **Compliance Access Key:** A long-lived API key with the `sk-ant-api01-` prefix, generated from the Claude Enterprise admin settings. Cortex uses this key to authenticate to the Anthropic Compliance API.

[shared B0040]

#### Task 1: Generate a Compliance Access Key

**Required Permissions:** You must be logged in as a **Primary Owner** (to create a key covering all linked organizations) or an **Organization Owner** (for single-organization scope).

1. Log in to your Claude Enterprise account at [https://claude.ai](https://claude.ai).
2. Navigate to **Organization settings** → **API**, or go directly to [https://claude.ai/admin-settings/api-access](https://claude.ai/admin-settings/api-access).
3. In the **Keys** section, click **Create key** (or **+ Create key**).
4. Enter a descriptive name for the key (for example, the name of your integration platform).
5. Select the compliance scopes required by your integration. Required scopes include:
   * `read:compliance_org_data`
   * `read:compliance_user_data`
   * `read:compliance_activities`
6. Click **Create**.
7.  Copy the generated key (beginning with `sk-ant-api01-`) immediately and store it securely.

    > The full key is displayed only once. If you close the window without saving it, you must delete the key and generate a new one. You must provide this value to Cortex during the onboarding process.

#### Task 2: Connect Anthropic Claude to Cortex

[/only]

[only XSIAM CLOUD-RT]

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Anthropic Claude.
4. Under **Recommended**, hover over the new Anthropic Claude integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Anthropic Claude** under **Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Compliance Access Key** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Anthropic Claude is successfully connected. Confirm the **Summary** details and click **Save instance**.

[/only]

[only XSIAM]

**Data Security**

To configure this connector, follow these steps:

**Warning:**
**Prerequisite**

**RBAC permissions**: Requires **View/Edit** permissions for **Log Collections**, **Data Sources**, and **Integrations** (under **Configurations > Data Collections**).

[/only]

[only CLOUD-PM]

1. In CortexCloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Anthropic Claude.
4. Under **Recommended**, hover over the new Anthropic Claude integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Anthropic Claude** under **Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Compliance Access Key** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Anthropic Claude is successfully connected. Confirm the **Summary** details and click **Save instance**.

[/only]

#### How to configure the Claude connector

Perform the following procedures in the order listed below.

#### Task 1. Enable Compliance API access

1. Sign in to the Claude.ai console using an account with **Primary Owner** privileges.
2. Click **Settings** in the left navigation menu, and select **Organization Settings**.
3. In **Organization Settings**, select the **API** tab.
4. Verify that the **Compliance API** option is enabled.

#### Task 2. Generate a Compliance API key and assign scopes

1. On the **API** tab, locate the **Keys** section and click **+ Create Key**.
2. Enter a name for the API key.
3. Under **Scopes**, select the required scopes:
   * `read:compliance_activities` — Read compliance activity logs and audit trails.
   * `read:compliance_org_data` — Read organization-level workspace metadata and asset definitions.
   * `read:compliance_user_data` — Read user identities, group memberships, and role assignments.
   * `delete:compliance_user_data` — Allow programmatic purging or remediation of non-compliant sensitive data.
4. Click **Create**.
5.  Copy the generated API key and store it securely.

    **Note:** You cannot retrieve the API key after you close the dialog.

#### Task 3. Configure Claude connector in Cortex

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. On the **Add Data Sources or Integrations** page, search for **Claude**, hover over it, and click **Add**.
4. Set up your Claude instance by following the wizard steps in the following tabs.

**Capabilities tab**

* Enter a unique name for the new connector instance.
*   Under **Select Capabilities**, select the capabilities that you want to enable.

    * **Data Security** to enable scanning and inventory collection across the selected repositories.
    * **Identity Posture** to maintain visibility and control over SaaS-based identities, including users, groups, roles, and granular permissions.

    **Note:** **Identity Posture** is automatically enabled when **Data Security** is selected and cannot be disabled during setup. Identity Posture is required for user and group validation and cross-tenant exposure analysis.
* Click **Next**.

**Connection tab**

[only XSIAM CLOUD-RT DSPM]

* Select your preferred authentication method:
  * **Recommended:** Paste your Anthropic Claude organization API key into the API key field.
  * **Advanced:** Select this option if your enterprise security policy requires separate authentication tokens for **Data Security** and **Identity Posture**.
* Click **Test** to validate the connection.
* If the connection is successful, the wizard displays a green **Verified** status indicator.
* Click **Save** to save the connection settings.
* Click **Next**.

[/only]

[only CLOUD-PM]

* On the **Connection** tab, select your preferred authentication method:
  * **Recommended:** Paste your Anthropic Claude organization API key into the API key field.
  * **Advanced:** Select this option if your enterprise security policy requires separate authentication tokens for **Data Security** and **Identity Posture**.
* Click **Test** to validate the connection.
* If the connection is successful, the wizard displays a green **Verified** status indicator.
* Click **Save** to save the connection settings.
* Click **Next**.

[/only]

**Summary tab**

[only XSIAM CLOUD-RT DSPM]

* Verify that each selected capability displays a **Connected** status.
* If validation succeeds, the wizard displays a **Verification Success** message.
* Click **Create Instance** to create the Claude connector.

[/only]

[only CLOUD-PM]

* On the **Summary** tab, verify that each selected capability displays a **Connected** status.
* If validation succeeds, the wizard displays a **Verification Success** message.
* Click **Create Instance** to create the Claude connector.

[/only]

#### Task 4. (Optional) Post verification

After configuration is complete, verify asset discovery and data security findings.

#### 1. Verify discovered assets

* Go to **Inventory** > **All Assets**.
* Filter the asset list by setting **Provider** to **Anthropic**.
* Verify that Cortex discovers the following supported asset types:
  * **Claude Personal Workspace:** Individual user conversations, chat history, and associated metadata.
  * **Claude Project:** Shared workspaces, custom prompt instructions, and attached knowledge repositories.

#### 2. Verify policy findings

* Select an asset to open the details panel.
* Click the **Overview** tab to review general properties and total finding counts.
* Click **Findings** or navigate to the **Compliance** tabs to review detected security findings, such as:
  * Personally identifiable information (PII)
  * API keys or secrets
  * Credit card numbers
  * Unauthorized data sharing
