# Must contain both upper and lower case letters in the password for external shared links
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002965
FType: Must contain both upper and lower case letters in the password for external shared links is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/must-contain-both-upper-and-lower-case-letters-in-the-password-for-external-shared-links

## Description

This setting is used to set both uppercase and lowercase letters in password for the link. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Enforce passwords for external share links' section. Enable the toggle button for 'Enforce passwords for external share links'. Select the checkbox against 'Must contain both upper and lower case letters'.
