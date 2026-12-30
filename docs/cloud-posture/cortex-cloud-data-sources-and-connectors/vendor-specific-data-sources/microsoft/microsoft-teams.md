# Microsoft Teams

Path: Cortex Cloud Posture Management > Cortex Cloud Data Sources and Connectors > Vendor-specific data sources and connectors > Microsoft > Microsoft Teams
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-teams
Products: cortex-cloud-posture, cortex-cloud
Summary: Use Microsoft Teams data for Cortex Cloud.
This connector includes the following capabilities and sub-capabilities (if applicable):

*   **Data Security:** Scan and protect Microsoft Teams data across channel messages, chats, and shared files. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license. Microsoft Teams Workspace content is classified into three exposure categories:

    * **Restricted:** Documents shared with one or more users outside the organization.
    * **External**: Documents shared with one or more users outside the organization.
    * **Organization-wide:** Documents shared with all members of the organization, such as through a “People in your organization” link or tenant-wide permissions.

    Microsoft Teams Personal Workspace content is classified into four exposure categories:

    * **External**: Documents shared with one or more users outside the organization.
    * **Restricted:** Documents shared with Internal Users.
* **Security Posture:** Detect, monitor and alert on settings of your Microsoft Teams application. This capability is available with any active Cortex XSIAM or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your Microsoft Teams application. This connector is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.

To configure this connector, follow these steps:

> **Warning:** **Prerequisite**
>
> **Warning:** **RBAC permissions**: Requires **View/Edit** permissions for **Log Collections**, **Data Sources**, and **Integrations** (under **Configurations & Data Collections**).

### How to configure the Microsoft Teams connector

Perform the following procedures in the order that they appear, below.

#### Task 1. Global Administrator access to the Azure portal

Sign in to the [Microsoft Azure portal](https://portal.azure.com/) as a Global Administrator. Use the [Create a Microsoft Entra ID](microsoft-365-new/create-a-microsoft-entra-id.md) page to obtain the following values:

* **Tenant ID:** Directory ID for your Microsoft Teams tenant.
* **Client ID:** Application ID generated during app registration.
* **Client Secret:** Client secret generated for the registered application.

#### Task 1: Configure the Microsoft Teams connector in Cortex Cloud

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Select **+ Add new**.
3. On the **Add Data Sources or Integrations** page, search for **Microsoft Teams**, hover over it, The new Microsoft Teams connector has the description: **Microsoft Teams integration for data security across channel messages, chats, and shared files | Microsoft Teams integration for security posture management**.
4. Select **Add**.
5. Set up your Microsoft Teams instance by following the wizard steps in the following tabs.

**Capabilities tab**

1. Enter a unique name for the new connector instance.
2. **Data Security** is selected automatically to scan and protect Microsoft Teams data across channel messages, chats, and shared files.
3. Select **Next**.

**Connection tab**

1. Enter the **Tenant ID**, then select **Apply**.
2. After the Tenant ID is validated, enter the **Client ID** and **Client Secret** in their respective fields.
3. Select **Test** to validate the connection settings.
4. If the connection is successful, the wizard displays a green **Verified** status indicator.

&gt; **Note:** **Note**
&gt;
&gt; **Note:** If validation fails because of incorrect field values, close the wizard and restart the workflow. The current wizard session cannot be reused after a validation failure.

5\. Select **Next** to proceed.

**Summary tab**

1. Verify that each selected capability displays a **Connected** status.
2. If validation succeeds, the wizard displays a **Verification Success** message.
3. Select **Create Instance** to create the Microsoft Teams connector.

#### Task 3. (Optional) Post verification

After onboarding is complete, verify asset discovery and data security findings.

**Verify discovered assets**

* Go to **Inventory** > **All Assets**.
* Filter the asset list by setting **Provider** to **Microsoft Teams**.
* Verify that Cortex discovers the following supported asset types:
  * **Microsoft Teams Workspace:** Mapped to Active Directory (AAD) Groups containing Public, Private, or Shared Channels.

**Verify policy findings**

* Select a OneDrive or other supported asset to open the details panel.
* Review the **Overview** tab for asset health and other details.
* Go to **Findings** to review detected security findings, including:
  * **Sensitive Content Detections:** Sensitive data matches, such as financial data, health records, credentials, API tokens, credit card numbers, and personally identifiable information (PII), detected in files stored in Microsoft Teams chat messages and conversations.
  * **Insecure Sharing and External Exposure:** Sensitive information shared in Microsoft Teams chats or conversations with external or guest users.

> **Note:** **Note**
>
> **Note:** * Any user addition to or removal from a Microsoft Teams group chat may take up to **6 hours** to be reflected.
> * ACLs for messages sent before a user is added to or removed from a Microsoft Teams group chat are not updated to reflect the membership change.
> **Note:** * After onboarding a connector, Cortex Cloud may take **24 hours to 7 days** to fully process the data and generate findings. If you attempt to re-onboard the same connector using the same credentials during this transition period, previously generated findings and other data may temporarily reappear.
