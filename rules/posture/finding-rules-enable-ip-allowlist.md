# Enable IP allowlist
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: INTERCOM_ACCOUNT
FID: 160003028
FType: IP allowlist is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-ip-allowlist

## Description

IP Allowlisting enables you to control who can access your workspace by specifying allowed IP addresses or ranges. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' at the bottom left corner. Click on the 'Workspace' dropdown from the extended left panel. Click on 'Security'. Navigate to 'workspace' tab. Navigate to the 'Authentication methods' section. Select the suggested value for the 'Google sign in' toggle button.
