---
description: Configure the Office 365 data collector in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Configure the Office 365 data collector

To receive logs from Microsoft Office 365, you must first configure the Data Sources & Integrations settings in Cortex XSIAM. After you set up data collection, Cortex XSIAM begins receiving new logs and data from the source.

## Before you begin

Complete the [prerequisites](prerequisites-for-microsoft-office-365-collection), including the Microsoft Entra ID app registration and API permissions. You need the **Tenant Domain**, **Application Client ID**, and **Secret** of the app to configure the collector.

## Configure the collector

1. Navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add New**, search for Office 365, then hover over it and click **Add**.
3. Specify the **Tenant Domain** of your Microsoft Entra ID tenant.
4. Obtain the **Application Client ID** and **Secret** for your Microsoft Entra ID (Azure AD) service from the Microsoft Entra ID console, and specify the values in Cortex XSIAM. These values enable Cortex XSIAM to authenticate with your Microsoft Entra ID (Azure AD) service.
5. Select the types of logs that you want to receive from Office 365. For a description of each option, see [Office 365 collection options](microsoft-office-365-collection-options).
   * **Office 365 Management Activity API**: Select the **Cloud Environment**, and then select one or more of the following log types: **Azure AD**, **Exchange Online**, **SharePoint Online**, **DLP**, **General**.
   * **Microsoft Graph API**: Select the **Cloud Environment**, and then select one or more of the following options:
     *   **Azure AD Authentication Logs**: Collects interactive sign-in events. To also collect non-interactive user, service principal, and Managed Identities sign-ins, select **Collect all sign-in event types**.

         <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><p><strong>Important</strong></p><p>Microsoft enforces service-specific API rate limits on the Microsoft Graph API. In large environments, this option should be used for evaluation purposes only. For production environments, use the Microsoft Azure Event Hub collector instead. For more information, see <a href="../../azure-event-hub/ingest-logs-from-microsoft-azure-event-hub">Ingest logs from Microsoft Azure Event Hub</a>.</p></div>
     * **Azure AD Audit Logs**
     * **Alerts**: Select **Security Alerts V2** (Default) or **Legacy Alerts (Deprecated)**. For more information, see [Alerts](../microsoft-office-365-collection-options#alerts).
     * **Emails**: Deprecated. Use the dedicated email collector instead. For more information, see [Ingest logs and data from Microsoft 365](../../microsoft-office-365-email/ingest-logs-and-data-from-microsoft-365).
6. Click **Test** to test the connection settings. To test the connection, you must select one or more log types. Cortex XSIAM then tests the connection settings for the selected log types.
7. If successful, click **Enable** to enable Office 365 log collection.

## Related topics

* [Prerequisites for Office 365 log collection](prerequisites-for-microsoft-office-365-collection)
* [Office 365 collection options](microsoft-office-365-collection-options)
* [Office 365 datasets and normalization](microsoft-office-365-datasets-and-normalization)
* [Ingest logs from Microsoft Office 365]()
