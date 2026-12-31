# Identity with Write Access to Sensitive Data
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: DSPM
Clouds: AWS; AZURE; GCP
FID: 80000043
FType: Identity has write access to sensitive data
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-write-access-to-sensitive-data

## Description

Identifies identities that hold write permissions on assets containing sensitive data. Write access allows identities to create, modify, overwrite, or delete sensitive information. Such access should be limited to the minimum required and regularly reviewed.
