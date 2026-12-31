# DC with UPN certificate mapping enabled
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0004 (TA0004)
Tech: T1649 (T1649)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/dc-with-upn-certificate-mapping-enabled

## Description

Identifies Domain Controllers with UPN certificate mapping enabled. This allows authentication based solely on the UPN in a certificate, making the DC vulnerable to ESC14 attacks.

## Remediation

Disable UPN certificate mapping on the Domain Controller by removing bit 0x04 from the CertificateMappingMethods registry key at HKLM\SYSTEM\CurrentControlSet\Services\Kdc. Set the value to exclude UPN-only mapping to prevent ESC14 attacks.
