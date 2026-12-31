# Certificate Expiration
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000129
FType: Certificate Expiration is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/certificate-expiration

## Description

Time until certificate expires. Recommended Value: At least [ 180 ]

## Remediation

Remediation Instructions: From the setup page on the lightning console expand the Security section of the navigation side bar. Click 'Certificate and Key Management' from the expanded section. If any certificate has less than 180 days until expiration, delete it and recreate if necessary.
