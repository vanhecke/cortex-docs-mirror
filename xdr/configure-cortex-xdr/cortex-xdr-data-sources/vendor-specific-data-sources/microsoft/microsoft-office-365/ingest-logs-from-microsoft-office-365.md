---
description: Ingest Microsoft Office 365 logs into Cortex XDR.
tags:
  - cortex-xdr
---

# Ingest logs from Microsoft Office 365

{% hint style="info" %}
#### Licenses

Requires the ITDR Module add-on and Data Collection add-on. For viewing alerts and Azure AD Activity Logs only the Data Collection add-on is required.
{% endhint %}

{% hint style="info" %}
#### **Note**

To ingest **email** logs and data from Microsoft Office 365, use the dedicated data collector. For more information, see [Ingest logs and data from Microsoft 365](../microsoft-office-365-email/ingest-logs-and-data-from-microsoft-365).
{% endhint %}

Cortex XDR can ingest the following logs and data from Microsoft Office 365 Management Activity API and Microsoft Graph API using the Office 365 data collector:

* Microsoft Office 365 audit events from Management Activity API, which provides information about various user, administrator, system, and policy actions and events from Office 365, Microsoft Entra ID (formerly known as Azure AD) and MDO activity logs.
*   Microsoft Entra ID (Azure AD) authentication and audit events from Microsoft Graph API.

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><h4><strong>Important</strong></h4><p>Microsoft enforces service-specific API rate limits on the Microsoft Graph API. In large environments, this option should be used for evaluation purposes only. For production environments, use the Microsoft Azure Event Hub collector instead. For more information, see <a href="../azure-event-hub/ingest-logs-from-microsoft-azure-event-hub">Ingest logs from Microsoft Azure Event Hub</a>.</p></div>

    When collecting Azure AD Authentication Logs, Cortex XDR can also collect all sign-in event types from a beta version of the Microsoft Graph API, which is still subject to change. In addition to classic interactive user sign-ins, selecting this option allows you to collect non-interactive user sign-ins, service principal sign-ins, and Managed Identities for Azure resource sign-ins.
* Microsoft 365 alerts from Microsoft Graph Security API are available for different products.
  * Microsoft Graph Security API v1 (Deprecated): Alerts from various products (including Microsoft Defender for Cloud and Microsoft Entra ID Protection) are available via this endpoint.
  * Microsoft Graph Security API v2 (GA): This endpoint provides a unified alerts API for Microsoft 365 Defender, Microsoft Defender for Identity, and Microsoft Purview Data Loss Prevention.

## Get started

1. Review the [prerequisites](ingest-logs-from-microsoft-office-365/prerequisites-for-microsoft-office-365-collection), including licenses and the Microsoft Entra ID app registration.
2. [Configure the Office 365 data collector](ingest-logs-from-microsoft-office-365/configure-the-microsoft-office-365-collector).

## Related topics

* [Office 365 collection options](ingest-logs-from-microsoft-office-365/microsoft-office-365-collection-options): Cloud environments, log types, Microsoft Graph API options, and the license requirements for alerts.
* [Office 365 datasets and normalization](ingest-logs-from-microsoft-office-365/microsoft-office-365-datasets-and-normalization): The datasets, vendors, and products created for each type of data, and whether the data is normalized.
