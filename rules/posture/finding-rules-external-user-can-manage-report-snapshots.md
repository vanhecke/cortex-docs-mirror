# External user can manage report snapshots
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002921
FType: External user can manage report snapshots is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/external-user-can-manage-report-snapshots

## Description

This setting allows external user for creating, sending, viewing, duplicating, and deleting snapshots. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on the 'User Types' from the left panel. Click on the 'Full licenses' tab. Click on 'Reports' under Categories. Toggle the 'Manage report snapshots' to the suggested value under under 'External User' user type.
