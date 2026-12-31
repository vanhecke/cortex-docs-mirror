# User-managed groups
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000945
FType: User-managed groups is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-managed-groups

## Description

This lets members create and manage groups. Recommended Value: Should be equal to [ On ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin console' from the left panel. Click on the 'Settings' option from the left panel. Navigate to the 'Members' section. Click on 'Groups'. Navigate to 'User-managed groups' section. Toggle the 'User-managed groups' to the suggested value. Click on the 'Save' button at the bottom.
