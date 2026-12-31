# Host with insecure authentication settings
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
FID: 90000031
FType: Host with insecure authentication settings
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/host-with-insecure-authentication-settings-ad-machine-account-c09639d7

## Description

Identifies domain controllers that support weak Kerberos encryption types (RC4 or DES). These encryption types are cryptographically weak and susceptible to various attacks including man-in-the-middle and deciphering attacks.
