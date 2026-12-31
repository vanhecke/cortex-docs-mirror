# Account supports Kerberos DES encryption
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/account-supports-kerberos-des-encryption

## Description

Identifies accounts with weak DES Kerberos encryption enabled. DES is cryptographically weak and enables attackers to crack Kerberos traffic far more easily.

## Remediation

Disable DES encryption for this account. In Active Directory Users and Computers, open the account properties and uncheck 'Use Kerberos DES encryption types for this account'. Alternatively, update the msDS-SupportedEncryptionTypes attribute to remove DES cipher suites and ensure AES is enabled.
