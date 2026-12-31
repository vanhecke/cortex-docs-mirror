# Domain controller supports RC4 or DES
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1558 (T1558)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-controller-supports-rc4-or-des

## Description

Identifies domain controllers that allow RC4 or DES encryption. Weak encryption can be exploited in Kerberos attacks such as man-in-the-middle and ticket decryption attacks.

## Remediation

Disable RC4 and DES encryption on the domain controller by configuring the 'Network security: Configure encryption types allowed for Kerberos' Group Policy setting. Remove DES_CBC_CRC, DES_CBC_MD5, and RC4_HMAC_MD5 from the allowed encryption types, keeping only AES128_HMAC_SHA1 and AES256_HMAC_SHA1. This can be found under Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options. Ensure all domain controllers and clients support AES encryption before making this change to avoid authentication failures.
