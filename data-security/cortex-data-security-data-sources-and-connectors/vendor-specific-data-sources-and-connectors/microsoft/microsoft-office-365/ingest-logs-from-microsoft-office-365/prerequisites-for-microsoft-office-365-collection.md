---
description: >-
  Prerequisites for collecting Microsoft Office 365 logs and data with Cortex
  Data Security.
tags:
  - cortex-data-security
---

# Prerequisites for Office 365 log collection

Before you configure the Office 365 data collector in Cortex Data Security, make sure that you meet the following requirements.

## Licenses

* Ingesting Microsoft Entra ID (formerly known as Azure AD) authentication and audit events from Microsoft Graph API requires a Microsoft Azure Premium 1 or Premium 2 license. Alternatively, if the directory type is Azure AD B2C, the sign-in reports are accessible through the API without any additional license requirement.
* To view alerts from the Microsoft Graph Security API, you must have the applicable Microsoft Defender licenses. For more information, see [License requirements for alerts](../microsoft-office-365-collection-options#license-requirements-for-alerts).

## Turn on auditing

{% hint style="info" %}
**Note**

When auditing is turned off from the default setting, you need to first [turn on auditing](https://learn.microsoft.com/en-us/microsoft-365/compliance/turn-audit-log-search-on-or-off?view=o365-worldwide#verify-the-auditing-status-for-your-organization) for your organization to collect Microsoft Office 365 audit events from the Management Activity API. Log duplication of up to 5% in Microsoft products is considered normal. In some cases, such as login to a portal using MFA, two log entries are recorded by design.
{% endhint %}

## Register an app in Microsoft Entra ID

From the Microsoft Entra ID console (formerly Azure AD console), create an app for Cortex Data Security with the applicable API permissions for the logs and data you want to collect. For more information on Microsoft Azure, see the following instructions in the Microsoft documentation portal.

* [Register an app](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app).
* [Add API permissions with type Application](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-configure-app-access-web-apis#add-permissions-to-access-web-apis).
* [Create an application secret](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal#create-a-new-application-secret).

## Required Azure AD / Entra ID API permissions

When registering the app for Cortex Data Security in the Microsoft Entra ID console, you must assign the permissions listed in the following table.

{% hint style="warning" %}
**Important**

All permissions listed below must be granted as Application Permissions, not Delegated permissions.
{% endhint %}

| Log type and data                                                 | API/Permission name                                                                                          |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Microsoft Office 365 audit events from Management Activity API    |                                                                                                              |
| Azure AD                                                          | Office 365 Management APIs → ActivityFeed.Read                                                               |
| Exchange Online                                                   | Office 365 Management APIs → ActivityFeed.Read                                                               |
| SharePoint Online                                                 | Office 365 Management APIs → ActivityFeed.Read                                                               |
| DLP                                                               | Office 365 Management APIs → ActivityFeed.ReadDlp                                                            |
| General                                                           | Office 365 Management APIs → ActivityFeed.Read                                                               |
| Azure AD authentication and audit events from Microsoft Graph API | <ul><li>Microsoft Graph → AuditLog.Read.All</li><li>Microsoft Graph → Directory.Read.All</li></ul>           |
| Alerts from Microsoft Graph Security API v1 and v2                | <ul><li>Microsoft Graph → SecurityAlert.Read.All</li><li>Microsoft Graph → SecurityEvents.Read.All</li></ul> |

## Next steps

* [Configure the Office 365 data collector](configure-the-microsoft-office-365-collector)
* [Office 365 collection options](microsoft-office-365-collection-options)
* [Ingest logs from Microsoft Office 365]()
