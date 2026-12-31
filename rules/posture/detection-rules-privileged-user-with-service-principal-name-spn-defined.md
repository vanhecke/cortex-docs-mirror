# Privileged user with Service Principal Name (SPN) defined
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privileged-user-with-service-principal-name-spn-defined

## Description

Identifies privileged accounts that have Service Principal Names (SPNs) defined. These accounts are targets for Kerberoasting attacks, allowing attackers to crack passwords offline.

## Remediation

Remove unnecessary SPNs from the privileged account. If the SPN is required, ensure the account uses a long, complex password (25+ characters) and enable AES encryption. Consider migrating the service to use a Group Managed Service Account (gMSA) instead.
