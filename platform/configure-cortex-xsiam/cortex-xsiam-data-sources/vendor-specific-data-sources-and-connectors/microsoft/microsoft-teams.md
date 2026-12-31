# Microsoft Teams
> Use Microsoft Teams data with Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-teams, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-teams, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-teams, data-security-documentation/cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-teams

[shared B0027]

*   **Data Security:** Scan and protect Microsoft Teams data across channel messages, chats, and shared files. This capability is available with any active Cortex Posture Security, Cortex, or Cortex license. Microsoft Teams Workspace content is classified into three exposure categories:

    * **Restricted:** Documents shared with one or more users outside the organization.
    * **External**: Documents shared with one or more users outside the organization.
    * **Organization-wide:** Documents shared with all members of the organization, such as through a “People in your organization” link or tenant-wide permissions.

    Microsoft Teams Personal Workspace content is classified into four exposure categories:

[only XSIAM]

    * **External**: Documents shared with one or more users outside the organization.
    * **Restricted:** Documents shared with Internal Users.
* **Security Posture:** Detect, monitor and alert on settings of your Microsoft Teams application. This capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your Microsoft Teams application. This sub-capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.

****Data Security****

[/only]

[only CLOUD-PM]

    * **External**: Documents shared with one or more users outside the organization.
    * **Restricted:** Documents shared with Internal Users.
* **Security Posture:** Detect, monitor and alert on settings of your Microsoft Teams application. This capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your Microsoft Teams application. This connector is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.

[/only]

[only CLOUD-RT DSPM]

    * **External**: Documents shared with one or more users outside the organization.
    * **Restricted:** Documents shared with Internal Users.

[/only]

To configure this connector, follow these steps:

**Warning:**
**Prerequisite**

**RBAC permissions**: Requires **View/Edit** permissions for **Log Collections**, **Data Sources**, and **Integrations** (under **Configurations & Data Collections**).

### How to configure the Microsoft Teams connector

Perform the following procedures in the order that they appear, below.

#### Task 1. Global Administrator access to the Azure portal

[only XSIAM]

Sign in to the [Microsoft Azure portal](https://portal.azure.com/) as a Global Administrator. Use the [Create a Microsoft Entra ID](microsoft-office-365/microsoft-365/create-a-microsoft-entra-id.md)page to obtain the following values:

[/only]

[only CLOUD-PM CLOUD-RT]

Sign in to the [Microsoft Azure portal](https://portal.azure.com/) as a Global Administrator. Use the [Create a Microsoft Entra ID](microsoft-office-365/microsoft-365/create-a-microsoft-entra-id.md) page to obtain the following values:

[/only]

[only DSPM]

Sign in to the [Microsoft Azure portal](https://portal.azure.com/) as a Global Administrator. Use the [Create a Microsoft Entra ID page](microsoft-office-365/microsoft-365/create-a-microsoft-entra-id.md) to obtain the following values:

[/only]

* **Tenant ID:** Directory ID for your Microsoft Teams tenant.
* **Client ID:** Application ID generated during app registration.
* **Client Secret:** Client secret generated for the registered application.

[only XSIAM CLOUD-RT DSPM]

#### Task 2. Configure the Microsoft Teams connector in Cortex

[/only]

[only XSIAM DSPM]

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. On the **Add Data Sources or Integrations** page, search for **Microsoft Teams**, hover over it, The new Microsoft Teams connector has the description: **Microsoft Teams integration for data security across channel messages, chats, and shared files | Microsoft Teams integration for security posture management**.
4. Click **Add.**

[/only]

[only XSIAM]

**Capabilities tab:**

* Enter a unique name for the new connector instance.
* **Data Security** is selected automatically to scan and protect Microsoft Teams data across channel messages, chats, and shared files.
* Click **Next**.

**Connection tab:**

[/only]

[only CLOUD-PM]

#### Task 1: Configure the Microsoft Teams connector in Cortex Cloud

[/only]

[only CLOUD-PM CLOUD-RT]

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Select **+ Add new**.
3. On the **Add Data Sources or Integrations** page, search for **Microsoft Teams**, hover over it, The new Microsoft Teams connector has the description: **Microsoft Teams integration for data security across channel messages, chats, and shared files | Microsoft Teams integration for security posture management**.
4. Select **Add**.
5. Set up your Microsoft Teams instance by following the wizard steps in the following tabs.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

**Capabilities tab**

[/only]

[only CLOUD-PM CLOUD-RT]

1. Enter a unique name for the new connector instance.
2. **Data Security** is selected automatically to scan and protect Microsoft Teams data across channel messages, chats, and shared files.
3. Select **Next**.

[/only]

[only DSPM]

1. Enter a unique name for the new connector instance.
2. **Data Security** is selected automatically to scan and protect Microsoft Teams data across channel messages, chats, and shared files.
3. Click **Next**.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

**Connection tab**

[/only]

[only XSIAM CLOUD-PM DSPM]

1. Enter the **Tenant ID**, then select **Apply**.
2. After the Tenant ID is validated, enter the **Client ID** and **Client Secret** in their respective fields.
3. Select **Test** to validate the connection settings.
4. If the connection is successful, the wizard displays a green **Verified** status indicator.

[/only]

[only CLOUD-RT]

1. On the **Connection** page, enter the **Tenant ID**, then select **Apply**.
2. After the Tenant ID is validated, enter the **Client ID** and **Client Secret** in their respective fields.
3. Select **Test** to validate the connection settings.
4. If the connection is successful, the wizard displays a green **Verified** status indicator.

[/only]

**Note:**
**Note**

If validation fails because of incorrect field values, close the wizard and restart the workflow. The current wizard session cannot be reused after a validation failure.

[only XSIAM DSPM]

5\. Click **Next** to proceed.

[/only]

[only XSIAM]

**Summary tab:**

* Verify that each selected capability displays a **Connected** status.
* If validation succeeds, the wizard displays a **Verification Success** message.
* Select **Create Instance** to create the Microsoft Teams connector.

[/only]

[only CLOUD-PM CLOUD-RT]

5\. Select **Next** to proceed.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

**Summary tab**

[/only]

[only CLOUD-PM DSPM]

1. Verify that each selected capability displays a **Connected** status.
2. If validation succeeds, the wizard displays a **Verification Success** message.
3. Select **Create Instance** to create the Microsoft Teams connector.

[/only]

[only XSIAM CLOUD-PM DSPM]

#### Task 3. (Optional) Post verification

[/only]

[only XSIAM]

After onboarding is complete, verify asset discovery and other findings.

#### 1. Verify discovered assets

[/only]

[only CLOUD-RT]

1. On the **Summary** page, verify that each selected capability displays a **Connected** status.
2. If validation succeeds, the wizard displays a **Verification Success** message.
3. Select **Create Instance** to create the Microsoft Teams connector.

#### Task 3: (Optional) Post verification

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

After onboarding is complete, verify asset discovery and data security findings.

**Verify discovered assets**

[/only]

* Go to **Inventory** > **All Assets**.
* Filter the asset list by setting **Provider** to **Microsoft Teams**.
* Verify that Cortex discovers the following supported asset types:
  * **Microsoft Teams Workspace:** Mapped to Active Directory (AAD) Groups containing Public, Private, or Shared Channels.

[only XSIAM]

#### 2. Verify policy findings

* Select a OneDrive or other supported asset to open the details panel.
* Review the **Overview** tab for asset health and other details.
* Go to **Findings** to review detected security findings, including:
  * **Sensitive Content Detections:** Sensitive data matches, such as financial data, health records, credentials, API tokens, credit card numbers, and personally identifiable information (PII), detected in files stored in Microsoft Teams chat messages and conversations.
  * **Insecure Sharing and External Exposure:** includes sensitive information shared in Microsoft Teams chats or conversations with external users or guest users.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

**Verify policy findings**

* Select a OneDrive or other supported asset to open the details panel.
* Review the **Overview** tab for asset health and other details.
* Go to **Findings** to review detected security findings, including:
  * **Sensitive Content Detections:** Sensitive data matches, such as financial data, health records, credentials, API tokens, credit card numbers, and personally identifiable information (PII), detected in files stored in Microsoft Teams chat messages and conversations.
  * **Insecure Sharing and External Exposure:** Sensitive information shared in Microsoft Teams chats or conversations with external or guest users.

[/only]

**Note:**
**Note**

* Any user addition to or removal from a Microsoft Teams group chat may take up to **6 hours** to be reflected.
* ACLs for messages sent before a user is added to or removed from a Microsoft Teams group chat are not updated to reflect the membership change.
* After onboarding a connector, Cortex may take **24 hours to 7 days** to fully process the data and generate findings. If you attempt to re-onboard the same connector using the same credentials during this transition period, previously generated findings and other data may temporarily reappear.
