# Restrict internal comment visibility for guest
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002901
FType: Internal comment visibility for guest is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-internal-comment-visibility-for-guest

## Description

This setting allows hiding internal comments while sharing files for approval with guest reviewers. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on 'Security' from the left panel. Navigate to the 'External sharing policy' section. Select the check box as suggested for 'Restrict internal comment visibility' under 'File approvals'. Click on the 'Save changes' button.
