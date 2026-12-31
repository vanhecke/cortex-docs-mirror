# Include Permissions-Policy HTTP header
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000199
FType: Include Permissions-Policy HTTP header is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/include-permissions-policy-http-header

## Description

Control whether browser features can be accessed from the pages that Salesforce serves for this org. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, and then select Session Settings. In the Browser Feature Permissions section, select Include Permissions-Policy HTTP header. click Save.
