# Trust with SID filtering disabled
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_TRUST
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/trust-with-sid-filtering-disabled

## Description

Identifies Active Directory domain trusts that do not have SID filtering properly configured. For forest trusts, this means SID History is enabled (TREAT_AS_EXTERNAL flag). For domain trusts, this means the quarantine flag is not set. Without SID filtering, an attacker who compromises a trusted domain can use SID History injection to escalate privileges across the trust boundary and potentially take control of the trusting domain.

## Remediation

For domain trusts, enable SID filtering quarantine: netdom trust <trusting_domain> /domain:<trusted_domain> /Quarantine:Yes. For forest trusts, disable SID History: netdom trust <trusting_domain> /domain:<trusted_domain> /EnableSIDHistory:No. Do not apply /Quarantine on a forest trust as it will break transitivity. Complete any in-progress migrations before enabling SID filtering, as it will block accounts using SID History from accessing resources across the trust.
