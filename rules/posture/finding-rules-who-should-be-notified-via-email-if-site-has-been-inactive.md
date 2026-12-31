# Who should be notified via email if site has been inactive?
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001446
FType: Who should be notified via email if site has been inactive? is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-should-be-notified-via-email-if-site-has-been-inactive

## Description

Recipients will be able to certify the site to keep it active. Recommended Value: Should be equal to [ SiteOwners,SiteAdmins ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Site lifecycle management' from left menu bar. Click on 'Edit Configuration. Select suggested value for 'Who should be notified via email if site has been inactive?' checkbox. Click on 'Save' button.
