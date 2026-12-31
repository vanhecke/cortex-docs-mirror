# Identity with Read Access to Sensitive Data
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: DSPM
Clouds: AWS; AZURE; GCP
FID: 80000044
FType: Identity has read access to sensitive data
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-read-access-to-sensitive-data

## Description

Identifies identities that hold read permissions on assets containing sensitive data. Read access allows identities to retrieve, collect, or exfiltrate sensitive information. Such access should be limited to the minimum required and regularly reviewed.
