# DC with weak certificate binding enabled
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
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/dc-with-weak-certificate-binding-enabled

## Description

Identifies Domain Controllers that do not enforce strong certificate binding. Without full enforcement (StrongCertificateBindingEnforcement = 2), the DC is vulnerable to certificate-based relay attacks.

## Remediation

Enable strong certificate binding enforcement on the Domain Controller by setting StrongCertificateBindingEnforcement to 2 (Full enforcement mode) in the registry at HKLM\SYSTEM\CurrentControlSet\Services\Kdc. This prevents certificate-based relay attacks.
