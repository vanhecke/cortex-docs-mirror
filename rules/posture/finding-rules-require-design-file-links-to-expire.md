# Require design file links to expire
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: FIGMA_ORGANIZATION
FID: 160002640
FType: Design file links to expire is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-design-file-links-to-expire

## Description

Setting help to set link expiry for public link sharing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the left sidebar. Select the 'Settings' tab. Navigate to 'External access'. Click on 'Public sharing'. Enable Public link sharing Select setting ''Require design file links to expire' as per suggested value Click on 'Save' button.
