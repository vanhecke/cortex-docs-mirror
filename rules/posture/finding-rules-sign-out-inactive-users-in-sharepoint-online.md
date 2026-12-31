# Sign out inactive users in SharePoint Online
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000632
FType: Sign out inactive users in SharePoint Online is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sign-out-inactive-users-in-sharepoint-online

## Description

Sign out inactive users in SharePoint Online to automatically log out users after a period of inactivity, reducing the risk of unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Microsoft 365 Admin Center: Go to SharePoint Admin Center > Policies > Access control -> Idle session sign-out. Turn on “Sign out inactive users automatically” Set a desired time for automatic sign-out and prior notice to users
