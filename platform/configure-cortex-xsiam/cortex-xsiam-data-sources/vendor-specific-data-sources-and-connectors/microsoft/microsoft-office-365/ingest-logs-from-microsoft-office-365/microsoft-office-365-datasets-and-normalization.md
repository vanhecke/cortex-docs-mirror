# Office 365 datasets and normalization
> Datasets, vendors, products, and normalization for Microsoft Office 365 data in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-datasets-and-normalization, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-datasets-and-normalization, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-datasets-and-normalization, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-datasets-and-normalization, data-security-documentation/cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/microsoft-office-365-datasets-and-normalization

When Cortex begins receiving logs, the app creates a new dataset for the different types of logs and data that you are collecting, which you can use to initiate XQL Search queries. For example queries, refer to the in-app XQL Library. For all Microsoft Office 365 logs, Cortex can also generate Cortex issues (Analytics, IOC, BIOC, and Correlation Rules), when relevant, from Office 365 logs. While Correlation Rules issues are generated on non-normalized and normalized logs, Analytics, IOC, and BIOC issues are only generated on normalized logs.

For the different types of data you can collect using the Office 365 data collector, the following table lists the different datasets, vendors, and products automatically configured, and whether the data is normalized.

| Data type | Dataset | Vendor | Product | Normalized data |
|---|---|---|---|---|
| Microsoft Office 365 audit events from Management Activity API | | | | |
|

- Microsoft Entra ID (Azure AD)

| `msft_o365_azure_ad_raw` | `msft` | `O365 Azure AD` | — |
|

- Exchange Online

| `msft_o365_exchange_online_raw` | `msft` | `O365 Exchange Online` | Cortex supports normalizing Exchange Online audit logs into stories, which are collected in a dataset called `saas_audit_logs*`. |
|

- SharePoint Online

| `msft_o365_sharepoint_online_raw` | `msft` | `O365 Sharepoint Online` | Cortex supports normalizing SharePoint Online audit logs into stories, which are collected in a dataset called `saas_audit_logs*`. |
|

- DLP

| `msft_o365_dlp_raw` | `msft` | `O365 DLP` | — |
|

- General

| `msft_o365_general_raw` | `msft` | `O365 General` | Cortex supports normalizing General audit logs into stories, which are collected in a dataset called `saas_audit_logs*`. |
| Microsoft Entra ID (Azure AD) authentication events from Microsoft Graph API | `msft_azure_ad_raw` | `msft` | `Azure AD` | When relevant, Cortex normalizes Azure AD authentication logs and Azure AD Sign-in logs to authentication stories. |
| Microsoft Entra ID (Azure AD) audit events from Microsoft Graph API | `msft_azure_ad_audit_raw` | `msft` | `Azure AD Audit` | When relevant, Cortex normalizes Azure AD audit logs to cloud audit logs stories. |
| Alerts from Microsoft Graph Security API v1 and v2 | `msft_graph_security_alerts_raw` | `msft` | `Security Alerts` | — |

**Note:**
**\*Note**

For the `saas_audit_logs` dataset, the Vendor is saas and Product is Audit Logs.

**Note:**
**Note**

In FedRAMP environments, Azure sign-in logs are not supported, due to vendor technical constraints.

## Related topics

* [Office 365 collection options](microsoft-office-365-collection-options.md): Details on each log type and option.
* [Configure the Office 365 data collector](configure-the-microsoft-office-365-collector.md)
* Ingest logs from Microsoft Office 365
