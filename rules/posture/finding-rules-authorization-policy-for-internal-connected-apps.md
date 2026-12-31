# Authorization policy for Internal connected apps
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MULESOFT_ORGANIZATION
FID: 160002741
FType: Authorization policy for Internal connected apps is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authorization-policy-for-internal-connected-apps

## Description

Setting help to restrict authorization of connected applications automatically authorize all internal Connected Apps. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Sign in to Anypoint Platform using an account that has the root Organization Administrator permission. In the navigation bar or the main Anypoint Platform page, click Access Management. Click Connected Apps. Click on Authorization section. Click on Configure button. Select Restricted Option. Automatically authorize all internal Connected Apps. Click on Save.
