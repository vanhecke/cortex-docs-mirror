# Admin can delete reports
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002922
FType: Admin can delete reports is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/admin-can-delete-reports

## Description

This setting allows admin to the management of report deletion. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on the 'User Types' from the left panel. Click on the 'Full licenses' tab. Click on 'Reports' under Categories. Toggle the 'Delete reports' to the suggested value under 'Admin' user type.
