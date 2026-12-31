# Trust with dangerous attribute set
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_TRUST
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0008 (TA0008)
Tech: T1558 (T1558)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/trust-with-dangerous-attribute-set

## Description

Identifies Active Directory domain trusts that have dangerous trust attributes set, specifically TRUST_ATTRIBUTE_CROSS_ORGANIZATION_ENABLE_TGT_DELEGATION (0x800) or TRUST_ATTRIBUTE_PIM_TRUST (0x400). These attributes allow Kerberos TGT delegation across the trust boundary or reduce SID filtering protection, enabling an attacker in a trusted domain to escalate privileges and potentially gain control of the trusting forest.

## Remediation

Disable TGT delegation on the trust relationship using: netdom.exe trust <trusting_domain> /domain:<trusted_domain> /EnableTGTDelegation:No. Alternatively, modify the trust's LDAP trustAttributes to remove the TRUST_ATTRIBUTE_CROSS_ORGANIZATION_ENABLE_TGT_DELEGATION (0x800) and TRUST_ATTRIBUTE_PIM_TRUST (0x400) flags. Review whether unconstrained delegation is required for any services across this trust. If delegation is needed, consider using resource-based constrained delegation instead, which is not impacted by this change.
