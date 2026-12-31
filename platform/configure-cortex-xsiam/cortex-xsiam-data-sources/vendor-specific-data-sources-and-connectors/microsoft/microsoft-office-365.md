# Microsoft Office 365
> Use Microsoft Office 365 data with Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Other versions: DSPM `../../../../cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/microsoft-office-365, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365

You can configure collecting Microsoft Office 365 logs and data using a Standard Collector, content pack integration (onboarded prior to July 26, 2026), or connectors:

[only XSIAM]

| Collection Method | Description |
|---|---|
| Standard Collector overview | Forward logs and data to Cortex XSIAM from Microsoft Office 365 Management Activity API and Microsoft Graph API using the Office 365 data source. |
| Link to Standard Collector instructions | The following types of logs and data can be ingested from Microsoft Office 365 Management Activity API and Microsoft Graph API:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

| Google Workspace vendor | Description |
|---|---|
| Standard Collector overview | Forward logs and data to Cortex from Microsoft Office 365 Management Activity API and Microsoft Graph API using the Office 365 data source. |
| Link to Standard Collector instructions | The following types of logs and data can be ingested from Microsoft Office 365 Management Activity API and Microsoft Graph API:

[/only]

- Microsoft Office 365 audit events from Management Activity API

- Microsoft Entra ID (Azure AD)

- Exchange Online

- SharePoint Online

- DLP

- General

- Microsoft Entra ID (Azure AD) authentication and audit events from Microsoft Graph API

- Microsoft 365 alerts from Microsoft Graph Security API are available for different products:

- Microsoft Graph Security API v1

- Microsoft Graph Security API v2

For more information, see [Ingest logs from Microsoft Office 365](microsoft-office-365/ingest-logs-from-microsoft-office-365.md).
|
| Links to content pack/integration details (onboarded prior to July 26, 2026) |

- The [Microsoft Exchange Online](https://cortex.marketplace.pan.dev/marketplace/details/MicrosoftExchangeOnline) content pack integrates with Exchange Online and Office 365 mail services to enable monitoring, searching, content retrieval, deletion of emails, and management of tenant allow/block lists. The content items in this pack include several playbooks focused on searching and deleting content, automations like GetEWSFolder and CreateCertificate, and the following integrations:

- [EWS O365](https://xsoar.pan.dev/docs/reference/integrations/ewso365): Use this integration to retrieve information on emails and activities in a target mailbox and perform operations such as deleting emails and attachments, moving email items, handling mail sending and replying including inline images, and retrieving out-of-office status information.

- [O365 - Security And Compliance - Content Search v2](https://xsoar.pan.dev/docs/reference/integrations/security-and-compliance-v2): Use this integration to manage security and compliance content search across organizational assets including emails, SharePoint sites, and OneDrives, and to perform actions like previewing and deleting emails. It includes the capability to delete an email for all recipients using the **`o365-sc-email-security-search-and-delete-email-office-365-quick-action`** command.

- [EWS Extension Online Powershell v3](https://xsoar.pan.dev/docs/reference/integrations/ews-extension-online-powershell-v3): Use this integration to retrieve information about mailboxes and users in your organization, and to retrieve and modify tenant allow/block lists. It includes commands that retrieve information about mailboxes and users, display client access settings, retrieve permissions, list recipient objects, and manage tenant allow/block list entries (add, remove, list, count). It also includes commands to enable or disable mail flow rules and mail forwarding, and to list message trace details.

- The [Microsoft Graph API](https://cortex.marketplace.pan.dev/marketplace/details/MicrosoftGraphAPI) content pack provides the capability to interact with Microsoft APIs that do not have dedicated integrations in Cortex, such as Mail Single-User. It includes the following integration:

- [Microsoft Graph API](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-api): Use this integration to interact with various Microsoft APIs, such as Mail Single-User, that currently lack dedicated integrations in Cortex. It includes commands that facilitate making specific API requests (**`msgraph-api-request`** which supports headers), managing the authentication process by generating login URLs (**`msgraph-api-generate-login-url`**) to support the OAuth consent dialog, and resetting the authentication context if needed (**`msgraph-api-auth-reset`**)

|
| Link to connector details |

[only XSIAM CLOUD-PM]

- [Microsoft 365 (new)](microsoft-office-365/microsoft-365.md)

[/only]

[only XSIAM]

- [Microsoft365 (legacy)](microsoft-office-365/microsoft365.md)

- [Microsoft 365 Copilot](microsoft-office-365/microsoft-365-copilot.md)

[/only]

[only XDR CLOUD-RT]

- [Microsoft 365](../../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/microsoft-365.md)

[/only]

[only XSIAM XDR CLOUD-PM]

- [Microsoft Graph](microsoft-office-365/microsoft-graph.md) (onboarded after July 26, 2026)

[/only]

[only CLOUD-RT]

- Microsoft Graph (onboarded after July 26, 2026)

[/only]

|
