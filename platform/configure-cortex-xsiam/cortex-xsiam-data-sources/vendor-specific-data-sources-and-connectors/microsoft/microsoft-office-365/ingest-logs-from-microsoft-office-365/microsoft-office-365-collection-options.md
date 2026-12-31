# Office 365 collection options
> Reference for the log types and options of the Office 365 data collector in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-collection-options, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-collection-options, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-collection-options, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-collection-options, data-security-documentation/cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-collection-options

When you configure the Office 365 data collector, you select the types of logs and data that Cortex collects. This topic describes each option. For the configuration steps, see [Configure the Office 365 data collector](configure-the-microsoft-office-365-collector.md).

## Office 365 Management Activity API

**Cloud Environment**: Select the cloud environment used by your organization:

* **Enterprise**: Default option for non-US Government tenants
* **GCC**: US Government Compliant Cloud tenants
* **GCC High**: US Government Compliant Cloud High tenants
* **DoD**: US Department of Defense tenants

**Log types**

*   **Azure AD**: Includes a subset of Azure AD audit events and Azure AD authentication events. There can be significant overlap between these and the **Azure AD Authentication Logs** originating from Microsoft Graph API.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

    **Note**
Use this option when you don’t want to grant permissions for Azure AD Authentication and Azure AD Audit.

* **Exchange Online**: Includes audit logs on [Azure Exchange mailboxes](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema#exchange-mailbox-schema) and [Exchange admin activities](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema#exchange-admin-schema) on the Office 365 Exchange.
* **SharePoint Online**: Includes audit events on SharePoint and OneDrive activities.
* **DLP**: Includes Microsoft 365 DLP events for Exchange, SharePoint, and OneDrive.
* **General**: Includes audit logs for [various Microsoft 365 applications](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema), such as Power BI and Microsoft Forms.

[/only]

[only DSPM]

    **Note**
<pre>`  * **Azure AD**: Includes subset of Azure AD audit events and Azure AD authentication events. There can be significant overlap between these and the Azure AD Authentication Logs originating from Microsoft Graph API. ### Note Use this option when you don’t want to grant permissions for Azure AD Authentication and Azure AD Audit.
    `</pre>
* **Exchange Online**: Includes audit logs on [Azure Exchange mailboxes](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema#exchange-mailbox-schema) and [Exchange admin activities](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema#exchange-admin-schema) on the Office 365 Exchange.
* **SharePoint Online**: Includes audit events on SharePoint and OneDrive activities.
* **DLP**: Includes Microsoft 365 DLP events for Exchange, SharePoint, and OneDrive.
* **General**: Includes audit logs for [various Microsoft 365 applications](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema), such as Power BI and Microsoft Forms.

[/only]

For more information, see the [Office 365 Management Activity API schema](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema).

## Microsoft Graph API

**Cloud Environment**: Select the cloud environment used by your organization:

* **Global Service**: Default option for non-US Government tenants
* **Government L4**: US Government Layer 4 tenants
* **Government L5 (DOD)**: US Government Layer 5 tenants

### Azure AD Authentication Logs

Collects interactive sign-in events using the Microsoft Graph API. These logs are part of Microsoft Entra ID (formerly Azure AD) and are found under [Microsoft Entra sign-in logs](https://docs.microsoft.com/en-us/azure/active-directory/reports-monitoring/concept-sign-ins).

**Warning:**
**Important**

[only XSIAM XDR]

Microsoft enforces service-specific API rate limits on the Microsoft Graph API. In large environments, this option should be used for evaluation purposes only. For production environments, use the Microsoft Azure Event Hub collector instead. For more information, see [Ingest logs from Microsoft Azure Event Hub](../../azure-event-hub/ingest-logs-from-microsoft-azure-event-hub.md).

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

Microsoft enforces service-specific API rate limits on the Microsoft Graph API. As a result, we don't recommend using this option in production environments. In large environments, this option should be used for evaluation purposes only.

[/only]

**Collect all sign-in event types**: When enabled, this option switches the collection to a beta version of the Microsoft Graph API. **This beta API may experience instability, collection lags, and temporary data gaps.** In addition to classic interactive user sign-ins, this option expands Azure AD Sign-in logs to include:

* Non-interactive user sign-ins.
* Service principal sign-ins.
* Managed Identities for Azure resource sign-ins.

### Azure AD Audit Logs

[Azure AD Audit logs](https://docs.microsoft.com/en-us/azure/active-directory/reports-monitoring/concept-audit-logs) includes different categories, such as User Management, Group Management and Application Management.

### Alerts

Alerts are collected with a delay of 5 minutes. When the **Alerts** checkbox is selected, define how alerts are collected by selecting one of the following options:

* **Security Alerts V2** (Default): Alerts are collected via the [v2 GA](https://learn.microsoft.com/en-us/graph/api/resources/security-alert?view=graph-rest-1.0) endpoint. This endpoint provides a unified alerts API for Microsoft 365 Defender, Microsoft Defender for Identity, and Microsoft Purview Data Loss Prevention.
  * Microsoft 365 Defender unified alerts API, which serves alerts from Microsoft 365 Defender, Microsoft Defender for Endpoint, Microsoft Defender for Office 365, Microsoft Defender for Identity, Microsoft Defender for Cloud Apps, and Microsoft Purview Data Loss Prevention (including any future new signals integrated into M365D).
* **Legacy Alerts (Deprecated)**: Alerts are collected via the **deprecated** Legacy Microsoft Graph Security API [v1](https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview?view=graph-rest-1.0\&preserve-view=true#legacy-alerts). Alerts from various products (including Microsoft Defender for Cloud and Microsoft Entra ID Protection) are available via this endpoint.
  * Microsoft Defender for Cloud, Azure Active Directory Identity Protection, Microsoft Defender for Cloud Apps, Microsoft Defender for Endpoint, Microsoft Defender for Identity, Microsoft 365, Azure Information Protection, and Azure Sentinel.

#### License requirements for alerts

To view alerts from the various products via the Microsoft Graph Security API versions, you need to ensure that you've set up the applicable licenses in Office 365. The table below lists the various licenses required for the different Microsoft Defender products. For more information on other Microsoft product licenses, see the Microsoft documentation.

| Product | Standalone license | E3 license | E3 + Security add-on license | E5 license | E5 Security license | E5 Compliance license |
|---|---|---|---|---|---|---|
| Microsoft Defender for Endpoint Plan 1 | ✓ | ✓ | ✓ | — | — | — |
| Microsoft Defender for Endpoint Plan 2 | — | — | ✓ | ✓ | ✓ | — |
| Microsoft Defender for Identity | — | — | ✓ | ✓ | ✓ | — |
| Microsoft Defender for Office 365 Plan 1 | ✓ | — | — | — | — | — |
| Microsoft Defender for Office 365 Plan 2 | ✓ | — | ✓ | ✓ | ✓ | — |
| Microsoft Defender for Cloud Apps | — | — | ✓ | ✓ | ✓ | ✓ |

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Emails

Deprecated. Use the dedicated email collector instead. For more information, see [Ingest logs and data from Microsoft 365](../../microsoft-office-365-email/ingest-logs-and-data-from-microsoft-365.md).

[/only]

## Related topics

* [Configure the Office 365 data collector](configure-the-microsoft-office-365-collector.md)
* [Office 365 datasets and normalization](microsoft-office-365-datasets-and-normalization.md)
* Ingest logs from Microsoft Office 365
