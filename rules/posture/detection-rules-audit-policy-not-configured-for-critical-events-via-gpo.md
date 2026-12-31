# Audit policy not configured for critical events via GPO
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0112 (TA0112)
Tech: T1685.001 (T1685.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/audit-policy-not-configured-for-critical-events-via-gpo

## Description

Identifies GPOs where audit policies are not configured for critical security events. Without proper auditing of account logon, logon events, account management, DS access, and policy changes, attacks against Active Directory go completely undetected.

## Remediation

Enable audit policies for all critical security event categories in the GPO. Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration and enable both Success and Failure for: Account Logon, Logon/Logoff, Account Management, DS Access, and Policy Change.
