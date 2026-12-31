# Entra ID User Has Not Registered Any MFA Method
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: SAAS_IDENTITY
Assets: ENTRAID_USER
FID: 200000007
FType: MFA not enrolled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/entra-id-user-has-not-registered-any-mfa-method

## Description

Identifies an Entra ID user that has no MFA method registered. Without MFA, the user account is protected only by a password, which can lead to account compromise.
