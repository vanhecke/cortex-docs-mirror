# Identity without MFA Found
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CIEM
Assets: AWS_IAM_USER; AZURE_ACTIVE_DIRECTORY_USER; GOOGLE_DOMAIN_USERS; OCI_IAM_USER
Clouds: AWS; AZURE; GCP; OCI
FID: 40000007
FType: Identity without MFA found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-without-mfa-found

## Description

Identifies cloud users that do not have Multi-Factor Authentication (MFA) enabled. Without MFA, identities are significantly more vulnerable to credential stuffing, phishing, and brute-force attacks, increasing the risk of unauthorized access and account takeover.
