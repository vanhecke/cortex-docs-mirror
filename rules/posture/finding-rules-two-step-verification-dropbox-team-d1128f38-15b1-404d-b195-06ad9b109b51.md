# Two-step verification
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000904
FType: Too many sign-in attempts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/two-step-verification-dropbox-team-d1128f38-15b1-404d-b195-06ad9b109b51

## Description

This setting enforces 2FA for all members of the Organization during login. Recommended Value: Should be equal to [ Required ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Two-step verification' option under 'Authentication' section. Select suggested value for 'Two-step verification' dropdown. Click on 'Save' button.
