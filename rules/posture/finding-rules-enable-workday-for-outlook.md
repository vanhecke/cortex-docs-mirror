# Enable Workday for Outlook
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002199
FType: Workday for Outlook is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-workday-for-outlook

## Description

Select this check box to enable Workday for Outlook. This feature is unavailable for new accounts. To approve time off and look up workers from within Office 365, use Workday for Microsoft Teams. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit tenant setup - system. Go to "Enable Workday for Outlook" select the suitable option Click on "OK" button at the bottom
