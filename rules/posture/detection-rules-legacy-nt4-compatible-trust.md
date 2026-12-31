# Legacy NT4 compatible trust
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_TRUST
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0008 (TA0008)
Tech: T1558 (T1558)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/legacy-nt4-compatible-trust

## Description

Identifies Active Directory domain trusts that are configured as legacy NT4 compatible (Downlevel or UplevelAndDownlevel type). These trusts use NTLM authentication instead of Kerberos, which is significantly weaker and more susceptible to credential relay and brute-force attacks. Unless the remote domain is running Windows NT 4.0, the trust should be recreated as a modern trust type.

## Remediation

Recreate the trust as a modern trust type. Delete the existing Downlevel trust and create a new Forest or External trust using Active Directory Domains and Trusts (domain.msc). Ensure the remote domain supports Kerberos authentication before recreating the trust. If the remote domain is genuinely running Windows NT 4.0, plan a migration to a supported Windows Server version.
