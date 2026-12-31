# Public File Sharing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001952
FType: Public File Sharing is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/public-file-sharing

## Description

This setting can be used to choose whether to allow members to share files externally by creating public URLs. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Settings' from the left panel and click on 'Organization settings'. Navigate to the 'Public File Sharing' section. Toggle the 'Public File Sharing' to the suggested value.
