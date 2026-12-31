# Configure the Office 365 data collector
> Configure the Office 365 data collector in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/configure-the-microsoft-office-365-collector, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/configure-the-microsoft-office-365-collector, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/configure-the-microsoft-office-365-collector, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/configure-the-microsoft-office-365-collector, data-security-documentation/cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/configure-the-microsoft-office-365-collector

To receive logs from Microsoft Office 365, you must first configure the Data Sources & Integrations settings in Cortex. After you set up data collection, Cortex begins receiving new logs and data from the source.

## Before you begin

Complete the [prerequisites](prerequisites-for-microsoft-office-365-collection.md), including the Microsoft Entra ID app registration and API permissions. You need the **Tenant Domain**, **Application Client ID**, and **Secret** of the app to configure the collector.

## Configure the collector

1. Navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add New**, search for Office 365, then hover over it and click **Add**.
3. Specify the **Tenant Domain** of your Microsoft Entra ID tenant.
4. Obtain the **Application Client ID** and **Secret** for your Microsoft Entra ID (Azure AD) service from the Microsoft Entra ID console, and specify the values in Cortex. These values enable Cortex to authenticate with your Microsoft Entra ID (Azure AD) service.
5. Select the types of logs that you want to receive from Office 365. For a description of each option, see [Office 365 collection options](microsoft-office-365-collection-options.md).
   * **Office 365 Management Activity API**: Select the **Cloud Environment**, and then select one or more of the following log types: **Azure AD**, **Exchange Online**, **SharePoint Online**, **DLP**, **General**.
   * **Microsoft Graph API**: Select the **Cloud Environment**, and then select one or more of the following options:
     *   **Azure AD Authentication Logs**: Collects interactive sign-in events. To also collect non-interactive user, service principal, and Managed Identities sign-ins, select **Collect all sign-in event types**.

[only XSIAM XDR]

         **Important**
Microsoft enforces service-specific API rate limits on the Microsoft Graph API. In large environments, this option should be used for evaluation purposes only. For production environments, use the Microsoft Azure Event Hub collector instead. For more information, see [Ingest logs from Microsoft Azure Event Hub](../../azure-event-hub/ingest-logs-from-microsoft-azure-event-hub.md).

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

#### **Important**
Microsoft enforces service-specific API rate limits on the Microsoft Graph API. As a result, we don't recommend using this option in production environments. In large environments, this option should be used for evaluation purposes only.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

     * **Azure AD Audit Logs**
     * **Alerts**: Select **Security Alerts V2** (Default) or **Legacy Alerts (Deprecated)**. For more information, see Alerts.
     * **Emails**: Deprecated. Use the dedicated email collector instead. For more information, see [Ingest logs and data from Microsoft 365](../../microsoft-office-365-email/ingest-logs-and-data-from-microsoft-365.md).
6. Click **Test** to test the connection settings. To test the connection, you must select one or more log types. Cortex then tests the connection settings for the selected log types.
7. If successful, click **Enable** to enable Office 365 log collection.

[/only]

[only DSPM]

     * **Azure AD Audit Logs**
     * **Alerts**: Select **Security Alerts V2** (Default) or **Legacy Alerts (Deprecated)**. For more information, see Alerts.
6. Click **Test** to test the connection settings. To test the connection, you must select one or more log types. Cortex Data Security then tests the connection settings for the selected log types.
7. If successful, click **Enable** to enable Office 365 log collection.

[/only]

## Related topics

* [Prerequisites for Office 365 log collection](prerequisites-for-microsoft-office-365-collection.md)
* [Office 365 collection options](microsoft-office-365-collection-options.md)
* [Office 365 datasets and normalization](microsoft-office-365-datasets-and-normalization.md)
* Ingest logs from Microsoft Office 365
