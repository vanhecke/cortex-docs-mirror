# OCI User is Identity Domain Administrator without MFA
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: OCI_IAM_USER
Clouds: OCI
GenFinding: no
Tactic: TA0042 (TA0042)
Tech: T1586 (T1586)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-user-is-identity-domain-administrator-without-mfa

## Description

Identifies OCI IAM users who are assigned the Identity Domain Administrator app role and do not have Multi-Factor Authentication (MFA) enabled. The Identity Domain Administrator role grants extensive administrative permissions over the identity domain, including the ability to manage users, groups, policies, and security settings. Without MFA, these accounts are more susceptible to credential-based attacks, and if compromised, an adversary could gain full administrative control over the identity domain.

## Remediation

OCI: OCI IAM User - Enforce MFA for the OCI IAM User, Remove the Identity Domain Administrator role from the user
