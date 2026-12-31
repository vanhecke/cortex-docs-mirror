# Allow sharing via external share links
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002973
FType: Allow sharing via external share links is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-sharing-via-external-share-links

## Description

Team members can create custom external share links for files and folders. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Allow sharing via external share links' section. Enable the 'Allow sharing via external share links' toggle button.
