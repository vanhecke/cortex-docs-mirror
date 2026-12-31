# Set a default expiration period for download links
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002975
FType: Default expiration period for download links is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-a-default-expiration-period-for-download-links

## Description

The default expiration period will be applied automatically when creating new download links. Users can manually change or disable the expiration date if required. Recommended Value: Should be equal to [ 7 days ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Allow sharing via download links' section. Enable the toggle button for 'Allow sharing via download links'. Select the suggested value for the 'Set expiration after' dropdown list.
