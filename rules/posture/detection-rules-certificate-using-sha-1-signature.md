# Certificate using SHA-1 signature
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_CERTIFICATE
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1649 (T1649)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/certificate-using-sha-1-signature

## Description

Identifies certificates stored in Active Directory that use the deprecated SHA-1 hashing algorithm. SHA-1 is cryptographically broken and certificates using it can be forged.

## Remediation

Replace the SHA-1 certificate with one using SHA-256 or stronger. Re-enroll the certificate using a certificate template configured with SHA-256 signing algorithm. Update the CA configuration if it's still issuing SHA-1 certificates.
