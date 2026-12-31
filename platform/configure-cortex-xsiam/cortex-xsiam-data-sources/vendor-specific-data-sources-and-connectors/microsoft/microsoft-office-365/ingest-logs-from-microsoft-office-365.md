# Ingest logs from Microsoft Office 365
> Collect Microsoft Office 365 data with Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365, data-security-documentation/cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365

[only XDR CLOUD-PM CLOUD-RT]

**Note:**
#### Licenses

Requires the ITDR Module add-on and Data Collection add-on. For viewing alerts and Azure AD Activity Logs only the Data Collection add-on is required.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Note:**
**Note**

To ingest **email** logs and data from Microsoft Office 365, use the dedicated data collector. For more information, see [Ingest logs and data from Microsoft 365](../microsoft-office-365-email/ingest-logs-and-data-from-microsoft-365.md).

[/only]

Cortex can ingest the following logs and data from Microsoft Office 365 Management Activity API and Microsoft Graph API using the Office 365 data collector:

* Microsoft Office 365 audit events from Management Activity API, which provides information about various user, administrator, system, and policy actions and events from Office 365, Microsoft Entra ID (formerly known as Azure AD) and MDO activity logs.
*   Microsoft Entra ID (Azure AD) authentication and audit events from Microsoft Graph API.

[only XSIAM XDR]

    **Important**
Microsoft enforces service-specific API rate limits on the Microsoft Graph API. In large environments, this option should be used for evaluation purposes only. For production environments, use the Microsoft Azure Event Hub collector instead. For more information, see [Ingest logs from Microsoft Azure Event Hub](../azure-event-hub/ingest-logs-from-microsoft-azure-event-hub.md).

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

#### **Important**
Microsoft enforces service-specific API rate limits on the Microsoft Graph API. As a result, we don't recommend using this option in production environments. In large environments, this option should be used for evaluation purposes only.

[/only]

    When collecting Azure AD Authentication Logs, Cortex can also collect all sign-in event types from a beta version of the Microsoft Graph API, which is still subject to change. In addition to classic interactive user sign-ins, selecting this option allows you to collect non-interactive user sign-ins, service principal sign-ins, and Managed Identities for Azure resource sign-ins.
* Microsoft 365 alerts from Microsoft Graph Security API are available for different products.
  * Microsoft Graph Security API v1 (Deprecated): Alerts from various products (including Microsoft Defender for Cloud and Microsoft Entra ID Protection) are available via this endpoint.
  * Microsoft Graph Security API v2 (GA): This endpoint provides a unified alerts API for Microsoft 365 Defender, Microsoft Defender for Identity, and Microsoft Purview Data Loss Prevention.

## Get started

1. Review the [prerequisites](ingest-logs-from-microsoft-office-365/prerequisites-for-microsoft-office-365-collection.md), including licenses and the Microsoft Entra ID app registration.
2. [Configure the Office 365 data collector](ingest-logs-from-microsoft-office-365/configure-the-microsoft-office-365-collector.md).

## Related topics

* [Office 365 collection options](ingest-logs-from-microsoft-office-365/microsoft-office-365-collection-options.md): Cloud environments, log types, Microsoft Graph API options, and the license requirements for alerts.
* [Office 365 datasets and normalization](ingest-logs-from-microsoft-office-365/microsoft-office-365-datasets-and-normalization.md): The datasets, vendors, and products created for each type of data, and whether the data is normalized.
