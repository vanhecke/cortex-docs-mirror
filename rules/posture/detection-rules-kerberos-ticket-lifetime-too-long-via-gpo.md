# Kerberos ticket lifetime too long via GPO
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0003 (TA0003)
Tech: T1558 (T1558)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/kerberos-ticket-lifetime-too-long-via-gpo

## Description

Identifies GPOs with Kerberos ticket lifetime settings that exceed secure defaults. Extended ticket lifetimes mean compromised tickets remain valid longer, allowing attackers more time to use stolen credentials for lateral movement and persistence.

## Remediation

Set Kerberos ticket lifetime settings to their secure defaults in the GPO. Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Kerberos Policy and set: Maximum lifetime for user ticket = 10 hours, Maximum lifetime for user ticket renewal = 7 days, Maximum lifetime for service ticket = 600 minutes.
