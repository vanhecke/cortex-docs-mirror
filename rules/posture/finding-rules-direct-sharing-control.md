# Direct sharing Control
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002972
FType: Direct sharing Control is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/direct-sharing-control

## Description

Allow direct sharing to Any external users or Only specific domains and external users. Recommended Value: Should be equal to [ Any external users ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Allow Direct sharing to External User or Specific Domains' section. Enable the 'Allow Direct sharing to External User or Specific Domains' toggle button. Select the suggested value for 'Allow direct sharing to'.
