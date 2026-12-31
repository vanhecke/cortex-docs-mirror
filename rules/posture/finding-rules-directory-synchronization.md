# Directory Synchronization
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002140
FType: Directory Synchronization is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/directory-synchronization

## Description

This setting automatically adds new users from the organization directory when synchronized. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Directory Synchronization' section. Select the suggested value for 'Directory Synchronization.
