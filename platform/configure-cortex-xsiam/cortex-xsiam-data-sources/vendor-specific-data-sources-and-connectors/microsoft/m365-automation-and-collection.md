# M365 Automation and Collection
> Use M365 Automation and Collection data with Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/m365-automation-and-collection, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/m365-automation-and-collection, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/m365-automation-and-collection, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/m365-automation-and-collection, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/m365-automation-and-collection

**Warning:**
**Important**

[only XSIAM XDR AGENTIX]

[shared B0037]

[/only]

[only XSIAM]

Automate and collect across Microsoft 365 and Office 365 services, including Exchange Online mail (EWS and Microsoft Graph), Outlook calendars, Microsoft Teams messaging and management, the Microsoft Management Activity (O365/Azure) audit feed, unified audit-log policy and compliance search, message trace, endpoint configuration management, and the Office 365 IP/URL feed. Send messages and notifications, manage mailboxes and teams, search and remediate email, and fetch issues, indicators, and logs from your M365 tenant.

[/only]

[only CLOUD-PM CLOUD-RT]

[shared B0038]

[/only]

[only XDR CLOUD-PM]

Automate and collect across Microsoft 365 and Office 365 services.

[/only]

[only CLOUD-RT]

Automate and collect across Microsoft 365 and Office 365 services, including Exchange Online mail (EWS and Microsoft Graph), Outlook calendars, Microsoft Teams messaging and management, the Microsoft Management Activity (O365/Azure) audit feed, unified audit-log policy and compliance search, message trace, endpoint configuration management, and the Office 365 IP/URL feed. Send messages and notifications, manage mailboxes and teams, search and remediate email, and fetch issues, indicators, and logs from your M365 tenant.

[/only]

[only AGENTIX]

Automate and collect across Microsoft 365 and Office 365 services, including Exchange Online mail (EWS and Microsoft Graph), Outlook calendars, Microsoft Teams messaging and management, the Microsoft Management Activity (O365/Azure) audit feed, unified audit-log policy and compliance search, endpoint configuration management, and the Office 365 IP/URL feed. Send messages and notifications, manage mailboxes and teams, search and remediate email, and fetch issues, indicators, and logs from your M365 tenant.

[/only]

[shared B0024]

[only XSIAM CLOUD-RT]

* [EWS Extension Online Powershell v3](https://xsoar.pan.dev/docs/reference/integrations/ews-extension-online-powershell-v3): This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [EWS v2](https://xsoar.pan.dev/docs/reference/integrations/ews-v2): Exchange Web Services and Office 365 (mail). This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [EWSO365](https://xsoar.pan.dev/docs/reference/integrations/ewso365): The new EWS O365 integration uses OAuth 2.0 protocol and can be used with Exchange Online and Office 365 (mail). This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [Microsoft Endpoint Configuration Manager](https://xsoar.pan.dev/docs/reference/integrations/microsoft-endpoint-configuration-manager): This sub-capability is available with any active Cortex license.
* [Microsoft Graph Calendar](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-calendar): O365 Outlook Calendar enables you to create and manage different calendars and events according to your requirements. This sub-capability is available with any active Cortex, or Cortex license.
* [Microsoft Graph Mail Single User](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-mail-single-user): This sub-capability is available with any active Cortex, or Cortex license.
* [Microsoft Management Activity API (O365 Azure Events)](https://xsoar.pan.dev/docs/reference/integrations/microsoft-management-activity-api-o365-azure-events): This sub-capability is available with any active Cortex Posture Security, or Cortex license.
* [Microsoft Teams](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams): Send messages and notifications to your team members. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [Microsoft Teams Management](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams-management): Manage teams and members in Microsoft Teams. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [Microsoft Teams via Webhook](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams-via-webhook): This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [Microsoft\_Graph\_Files](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-files): Use the O365 File Management (Onedrive/Sharepoint/Teams) integration to enable your app to get authorized access to files in OneDrive, SharePoint, and MS Teams across your entire organization. This integration requires admin consent. This sub-capability is available with any active Cortex, or Cortex license.
* [MicrosoftGraphMail](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-mail): Microsoft Graph lets your app get authorized access to a user's Outlook mail data in a personal or organization account. This sub-capability is available with any active Cortex, or Cortex license.
* [MicrosoftPolicyAndComplianceAuditLog](https://xsoar.pan.dev/docs/reference/integrations/microsoft-policy-and-compliance-audit-log): Use the integration to get logs from the O365 service. This sub-capability is available with any active Cortex Posture Security, or Cortex license.
* O365 Message Trace: This sub-capability is available with any active Cortex license.
* [Office 365 Feed](https://xsoar.pan.dev/docs/reference/integrations/office-365-feed): This sub-capability is available with any active Cortex license.

[/only]

[only XDR]

* [EWS Extension Online Powershell v3](https://xsoar.pan.dev/docs/reference/integrations/ews-extension-online-powershell-v3): This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [EWS v2](https://xsoar.pan.dev/docs/reference/integrations/ews-v2): Exchange Web Services and Office 365 (mail). This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [EWSO365](https://xsoar.pan.dev/docs/reference/integrations/ewso365): The new EWS O365 integration uses OAuth 2.0 protocol and can be used with Exchange Online and Office 365 (mail). This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph Calendar](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-calendar): O365 Outlook Calendar enables you to create and manage different calendars and events according to your requirements. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph Mail Single User](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-mail-single-user): This sub-capability is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Teams](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams): Send messages and notifications to your team members. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Teams Management](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams-management): Manage teams and members in Microsoft Teams. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Teams via Webhook](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams-via-webhook): This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft\_Graph\_Files](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-files): Use the O365 File Management (Onedrive/Sharepoint/Teams) integration to enable your app to get authorized access to files in OneDrive, SharePoint, and MS Teams across your entire organization. This integration requires admin consent. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphMail](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-mail): Microsoft Graph lets your app get authorized access to a user's Outlook mail data in a personal or organization account. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[only CLOUD-PM]

* [EWS Extension Online Powershell v3](https://xsoar.pan.dev/docs/reference/integrations/ews-extension-online-powershell-v3): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [EWS v2](https://xsoar.pan.dev/docs/reference/integrations/ews-v2): Exchange Web Services and Office 365 (mail). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [EWSO365](https://xsoar.pan.dev/docs/reference/integrations/ewso365): The new EWS O365 integration uses OAuth 2.0 protocol and can be used with Exchange Online and Office 365 (mail). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph Calendar](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-calendar): O365 Outlook Calendar enables you to create and manage different calendars and events according to your requirements. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph Mail Single User](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-mail-single-user): This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Management Activity API (O365 Azure Events)](https://xsoar.pan.dev/docs/reference/integrations/microsoft-management-activity-api-o365-azure-events): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [Microsoft Teams](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams): Send messages and notifications to your team members. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Teams Management](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams-management): Manage teams and members in Microsoft Teams. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Teams via Webhook](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams-via-webhook): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft\_Graph\_Files](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-files): Use the O365 File Management (Onedrive/Sharepoint/Teams) integration to enable your app to get authorized access to files in OneDrive, SharePoint, and MS Teams across your entire organization. This integration requires admin consent. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphMail](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-mail): Microsoft Graph lets your app get authorized access to a user's Outlook mail data in a personal or organization account. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftPolicyAndComplianceAuditLog](https://xsoar.pan.dev/docs/reference/integrations/microsoft-policy-and-compliance-audit-log): Use the integration to get logs from the O365 service. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.

[/only]

[only AGENTIX]

* [EWS Extension Online Powershell v3](https://xsoar.pan.dev/docs/reference/integrations/ews-extension-online-powershell-v3): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [EWS v2](https://xsoar.pan.dev/docs/reference/integrations/ews-v2): Exchange Web Services and Office 365 (mail). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [EWSO365](https://xsoar.pan.dev/docs/reference/integrations/ewso365): The new EWS O365 integration uses OAuth 2.0 protocol and can be used with Exchange Online and Office 365 (mail). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Endpoint Configuration Manager](https://xsoar.pan.dev/docs/reference/integrations/microsoft-endpoint-configuration-manager): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Microsoft Graph Calendar](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-calendar): O365 Outlook Calendar enables you to create and manage different calendars and events according to your requirements. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph Mail Single User](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-mail-single-user): This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Management Activity API (O365 Azure Events)](https://xsoar.pan.dev/docs/reference/integrations/microsoft-management-activity-api-o365-azure-events): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [Microsoft Teams](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams): Send messages and notifications to your team members. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Teams Management](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams-management): Manage teams and members in Microsoft Teams. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Teams via Webhook](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams-via-webhook): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft\_Graph\_Files](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-files): Use the O365 File Management (Onedrive/Sharepoint/Teams) integration to enable your app to get authorized access to files in OneDrive, SharePoint, and MS Teams across your entire organization. This integration requires admin consent. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphMail](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-mail): Microsoft Graph lets your app get authorized access to a user's Outlook mail data in a personal or organization account. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftPolicyAndComplianceAuditLog](https://xsoar.pan.dev/docs/reference/integrations/microsoft-policy-and-compliance-audit-log): Use the integration to get logs from the O365 service. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [Office 365 Feed](https://xsoar.pan.dev/docs/reference/integrations/office-365-feed): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.

[/only]

[shared B0025]
