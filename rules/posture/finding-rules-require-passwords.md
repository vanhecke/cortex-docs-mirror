# Require passwords
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: FIGMA_ORGANIZATION
FID: 160002639
FType: Passwords is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-passwords

## Description

Setting help to enable password requirement for public link sharing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the left sidebar. Select the 'Settings' tab. Navigate to 'External access'. Click on 'Public sharing'. Enable Public link sharing Select setting ''Require passwords' as per suggested value Click on 'Save' button.
