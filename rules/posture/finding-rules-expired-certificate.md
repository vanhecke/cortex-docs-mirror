# Expired Certificate
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000103
FType: Expired Certificate is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/expired-certificate

## Description

Number of expired certificates. Recommended Value: Should be equal to [ 0 ]

## Remediation

Remediation Instructions: From the setup page on the lightning console expand the Security section of the navigation side bar. Click 'Certificate and Key Management' from the expanded section. If any certificate has expired, delete it and recreate if necessary.
