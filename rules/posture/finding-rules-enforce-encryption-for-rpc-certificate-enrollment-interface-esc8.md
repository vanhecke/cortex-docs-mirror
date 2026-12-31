# Enforce encryption for RPC certificate enrollment interface (ESC8)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000294
FType: Encryption for RPC certificate enrollment interface (ESC8) is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-encryption-for-rpc-certificate-enrollment-interface-esc8

## Description

Enforce encryption for RPC certificate enrollment interface (ESC8) to protect sensitive information during certificate enrollment processes. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To require packet encryption for RPC enrollment, execute the following command and then restart the certsvc service: certutil -setreg CA InterfaceFlags +IF_ENFORCEENCRYPTICERTREQUEST net stop certsvc & net start certsvc
