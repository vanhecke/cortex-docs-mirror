# Ingest logs from Microsoft Office 365

Path: Cortex Data Security Documentation > Cortex Data Security Data Sources and Connectors > Vendor-specific data sources and connectors > Microsoft > Microsoft Office 365 > Ingest logs from Microsoft Office 365
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365
Products: cortex-data-security
Summary: Collect Microsoft Office 365 data with Cortex Data Security.
Cortex Data Security can ingest the following logs and data from Microsoft Office 365 Management Activity API and Microsoft Graph API using the Office 365 data collector:

* Microsoft Office 365 audit events from Management Activity API, which provides information about various user, administrator, system, and policy actions and events from Office 365, Microsoft Entra ID (formerly known as Azure AD) and MDO activity logs.
*   Microsoft Entra ID (Azure AD) authentication and audit events from Microsoft Graph API.

    > **Warning:**
> Microsoft enforces service-specific API rate limits on the Microsoft Graph API. As a result, we don't recommend using this option in production environments. In large environments, this option should be used for evaluation purposes only.

    When collecting Azure AD Authentication Logs, Cortex Data Security can also collect all sign-in event types from a beta version of the Microsoft Graph API, which is still subject to change. In addition to classic interactive user sign-ins, selecting this option allows you to collect non-interactive user sign-ins, service principal sign-ins, and Managed Identities for Azure resource sign-ins.
* Microsoft 365 alerts from Microsoft Graph Security API are available for different products.
  * Microsoft Graph Security API v1 (Deprecated): Alerts from various products (including Microsoft Defender for Cloud and Microsoft Entra ID Protection) are available via this endpoint.
  * Microsoft Graph Security API v2 (GA): This endpoint provides a unified alerts API for Microsoft 365 Defender, Microsoft Defender for Identity, and Microsoft Purview Data Loss Prevention.

## Get started

1. Review the [prerequisites](ingest-logs-from-microsoft-office-365/prerequisites-for-microsoft-office-365-collection.md), including licenses and the Microsoft Entra ID app registration.
2. [Configure the Office 365 data collector](ingest-logs-from-microsoft-office-365/configure-the-microsoft-office-365-collector.md).

## Related topics

* [Office 365 collection options](ingest-logs-from-microsoft-office-365/microsoft-office-365-collection-options.md): Cloud environments, log types, Microsoft Graph API options, and the license requirements for alerts.
* [Office 365 datasets and normalization](ingest-logs-from-microsoft-office-365/microsoft-office-365-datasets-and-normalization.md): The datasets, vendors, and products created for each type of data, and whether the data is normalized.
