# How long after the last activity should a site be considered inactive?
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001445
FType: Inactive-site retention policy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/how-long-after-the-last-activity-should-a-site-be-considered-inactive

## Description

Includes activity on the site, files, and any connected resources like Microsoft Teams, Viva Engage, or Exchange. Recommended Value: Should be equal to [ 30 ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Site lifecycle management' from left menu bar. Click on 'Edit Configuration. Select suggested value for 'How long after the last activity should a site be considered inactive?' checkbox. Click on 'Save' button.
