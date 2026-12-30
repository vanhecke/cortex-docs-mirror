# M365 Automation and Collection

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Cortex AgentiX Data Sources and Connectors > Vendor-specific data sources and connectors > Microsoft > M365 Automation and Collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/m365-automation-and-collection
Products: cortex-agentix
Summary: Use M365 Automation and Collection data for Cortex AgentiX.
> **Warning:** **Important**
>
> **Warning:** This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../../marketplace.md).

Automate and collect across Microsoft 365 and Office 365 services, including Exchange Online mail (EWS and Microsoft Graph), Outlook calendars, Microsoft Teams messaging and management, the Microsoft Management Activity (O365/Azure) audit feed, unified audit-log policy and compliance search, endpoint configuration management, and the Office 365 IP/URL feed. Send messages and notifications, manage mailboxes and teams, search and remediate email, and fetch issues, indicators, and logs from your M365 tenant.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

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
* [Microsoft_Graph_Files](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-files): Use the O365 File Management (Onedrive/Sharepoint/Teams) integration to enable your app to get authorized access to files in OneDrive, SharePoint, and MS Teams across your entire organization. This integration requires admin consent. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphMail](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-mail): Microsoft Graph lets your app get authorized access to a user's Outlook mail data in a personal or organization account. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftPolicyAndComplianceAuditLog](https://xsoar.pan.dev/docs/reference/integrations/microsoft-policy-and-compliance-audit-log): Use the integration to get logs from the O365 service. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [Office 365 Feed](https://xsoar.pan.dev/docs/reference/integrations/office-365-feed): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.

To configure this connector, follow the steps outlined in the configuration wizard.
