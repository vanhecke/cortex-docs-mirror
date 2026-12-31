# Identity with Config Access to Sensitive Data
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: DSPM
Clouds: AWS; AZURE; GCP
FID: 80000045
FType: Identity has config access to sensitive data
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-config-access-to-sensitive-data

## Description

Identifies identities that hold configuration permissions on assets containing sensitive data. Configuration access allows modifying security controls, access policies, encryption settings, or other settings governing the sensitive destination. Such access should be limited to the minimum required and regularly reviewed.
