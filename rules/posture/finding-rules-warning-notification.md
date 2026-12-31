# Warning notification
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000051
FType: Warning notification is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/warning-notification

## Description

Notifications include: Warnings when the organization's rate limit usage exceeds the threshold; currently, the threshold is set at 60% for API products and at 90% for workforce products. Violations occur when the organization's rate limit usage reaches 100%. Recommended Value: At least [ 60 ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Account. In the "Rate Limiting Communications" section, click on "Edit". Select the "Enable Rate Limiting Communications" checkbox to enable emails about your organization's rate limit usage. Click, save.
