# User deprovisions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000088
FType: User deprovisions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-deprovisions

## Description

User deploys provisioning notifications to Admin. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Okta Admin Console with your Admin account. Navigate to Settings > Account. In the Admin email notifications section, click on Edit; go to the Global notifications. Checkbox user deprovisioning. Click "Save".
