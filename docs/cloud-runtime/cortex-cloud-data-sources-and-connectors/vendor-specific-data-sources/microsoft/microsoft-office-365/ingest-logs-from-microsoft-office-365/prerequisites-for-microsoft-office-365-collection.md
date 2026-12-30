# Prerequisites for Office 365 log collection

Path: Cortex Cloud Runtime Security > Cortex Cloud Data Sources and Connectors > Vendor-specific data sources and connectors > Microsoft > Microsoft Office 365 > Ingest logs from Microsoft Office 365 > Prerequisites for Office 365 log collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/prerequisites-for-microsoft-office-365-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/prerequisites-for-microsoft-office-365-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/microsoft-office-365/ingest-logs-from-microsoft-office-365/prerequisites-for-microsoft-office-365-collection
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Prerequisites for collecting Microsoft Office 365 logs and data with Cortex Cloud.

Before you configure the Office 365 data collector in Cortex Cloud, make sure that you meet the following requirements.

## Licenses

* Ingesting Microsoft Entra ID (formerly known as Azure AD) authentication and audit events from Microsoft Graph API requires a Microsoft Azure Premium 1 or Premium 2 license. Alternatively, if the directory type is Azure AD B2C, the sign-in reports are accessible through the API without any additional license requirement.
* To view alerts from the Microsoft Graph Security API, you must have the applicable Microsoft Defender licenses. For more information, see [License requirements for alerts](microsoft-office-365-collection-options.md).

## Turn on auditing

> **Note:** #### **Note**
>
> **Note:** When auditing is turned off from the default setting, you need to first [turn on auditing](https://learn.microsoft.com/en-us/microsoft-365/compliance/turn-audit-log-search-on-or-off?view=o365-worldwide#verify-the-auditing-status-for-your-organization) for your organization to collect Microsoft Office 365 audit events from the Management Activity API. Log duplication of up to 5% in Microsoft products is considered normal. In some cases, such as login to a portal using MFA, two log entries are recorded by design.

## Register an app in Microsoft Entra ID

From the Microsoft Entra ID console (formerly Azure AD console), create an app for Cortex Cloud with the applicable API permissions for the logs and data you want to collect. For more information on Microsoft Azure, see the following instructions in the Microsoft documentation portal.

* [Register an app](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app).
* [Add API permissions with type Application](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-configure-app-access-web-apis#add-permissions-to-access-web-apis).
* [Create an application secret](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal#create-a-new-application-secret).

## Required Azure AD / Entra ID API permissions

When registering the app for Cortex Cloud in the Microsoft Entra ID console, you must assign the permissions listed in the following table.

> **Warning:** #### **Important**
>
> **Warning:** All permissions listed below must be granted as Application Permissions, not Delegated permissions.

- Microsoft Office 365 audit events from Management Activity API: 
- Azure AD: Office 365 Management APIs → ActivityFeed.Read
- Exchange Online: Office 365 Management APIs → ActivityFeed.Read
- SharePoint Online: Office 365 Management APIs → ActivityFeed.Read
- DLP: Office 365 Management APIs → ActivityFeed.ReadDlp
- General: Office 365 Management APIs → ActivityFeed.Read
- Azure AD authentication and audit events from Microsoft Graph API: Microsoft Graph → AuditLog.Read.All
- Azure AD authentication and audit events from Microsoft Graph API: Microsoft Graph → Directory.Read.All
- Alerts from Microsoft Graph Security API v1 and v2: Microsoft Graph → SecurityAlert.Read.All
- Alerts from Microsoft Graph Security API v1 and v2: Microsoft Graph → SecurityEvents.Read.All

## Next steps

* [Configure the Office 365 data collector](configure-the-microsoft-office-365-collector.md)
* [Office 365 collection options](microsoft-office-365-collection-options.md)
* [Ingest logs from Microsoft Office 365]()
