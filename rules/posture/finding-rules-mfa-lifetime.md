# MFA lifetime
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002947
FType: MFA lifetime is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mfa-lifetime

## Description

MFA Lifetime refers to the duration for which users will not be enforced to use MFA after signing in from a trusted browser. Recommended Value: Should be equal to [ 1 day ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' & the side dashboard will open. Click on the 'Multi-factor Authentication' tab. Click on the 'Setup' button. Navigate to the 'MFA lifetime' section. Select the suggested value for the 'MFA lifetime' dropdown. Click on the 'Update Policy' button.
