# Set a default expiration period for external shared links
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002966
FType: Default expiration period for external shared links is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-a-default-expiration-period-for-external-shared-links

## Description

This setting allows setting the default expiration period when creating external share links and download links. Recommended Value: Should be equal to [ 7 days ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Set a default expiration period for external share links' section. Enable the toggle button for 'Set a default expiration period for external share links'. Select the suggested value for the 'Set expiration after' dropdown list.
