# Include sites with retention policies and retention holds
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001443
FType: Include sites with retention policies and retention holds is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/include-sites-with-retention-policies-and-retention-holds

## Description

Sites that are under retention policies or retention holds (for compliance or legal reasons) are included in the lifecycle management policy. This means these sites will be evaluated for inactivity, and-depending on your policy-site owners may receive notifications to certify activity or consider deletion, just like any other site. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Site lifecycle management' from left menu bar. Click on 'Scope and Edit Scope. Select suggested value for 'Include sites with retention policies and retention holds' checkbox. Click on 'Save' button.
