# Allow backup recovery codes
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002948
FType: Allow backup recovery codes is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-backup-recovery-codes

## Description

Users will be able to generate and use backup recovery codes when they have trouble signing in. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' & the side dashboard will open. Click on the 'Multi-factor Authentication' tab. Click on the 'Setup' button. Toggle the 'Allow backup recovery codes' to the suggested value. Click on the 'Update Policy' button.
