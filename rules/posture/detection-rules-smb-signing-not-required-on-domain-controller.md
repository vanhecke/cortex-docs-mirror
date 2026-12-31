# SMB signing not required on Domain Controller
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/smb-signing-not-required-on-domain-controller

## Description

Identifies Domain Controllers where SMB signing is not enforced. Disabling SMB signing makes the server vulnerable to SMB relay attacks.

## Remediation

Enable SMB signing on the Domain Controller. Configure the 'Microsoft network server: Digitally sign communications (always)' Group Policy setting to 'Enabled'. Also enable 'Microsoft network client: Digitally sign communications (always)' on all domain members.
