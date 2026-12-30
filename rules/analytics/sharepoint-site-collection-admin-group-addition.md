# SharePoint Site Collection admin group addition

ID: analytics/sharepoint-site-collection-admin-group-addition
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection

A user made an addition to the site collection administrators group in SharePoint.

## Goal

Elevate permissions and establish persistence.

## Response

Check the IP address from which the access originated. Verify the activity with the performing user. Follow further actions done by the account.

## Variation 1: SharePoint site collection admin added to personal site

Name: SharePoint site collection admin added to personal site
Description: A user was added as a site collection admin to a personal site, indicating that the user has accessed the SharePoint service for the first time.

## Variation 2: Abnormal SharePoint Site Collection admin group addition

Name: Abnormal SharePoint Site Collection admin group addition
Severity: Low
Description: A user made an addition to the site collection administrators group in SharePoint. This user has not made any SharePoint site admin additions over the past 30 days.
