# External sharing for regular user
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002912
FType: External sharing for regular user is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/external-sharing-for-regular-user

## Description

This setting allows regular user sharing tasks, projects, and folders with non-internal users. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on the 'User Types' from the left panel. Click on the 'Full licenses' tab. Click on 'Sharing' under Categories. Toggle the 'External sharing' to the suggested value under Regular User.
