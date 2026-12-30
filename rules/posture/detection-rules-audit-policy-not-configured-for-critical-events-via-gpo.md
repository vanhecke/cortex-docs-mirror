# Audit policy not configured for critical events via GPO

ID: posture/detection-rules-audit-policy-not-configured-for-critical-events-via-gpo
Severity: High
Type: Detection
MITRE: T1685.001 (T1685.001) (T1685.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies GPOs where audit policies are not configured for critical security events. Without proper auditing of account logon, logon events, account management, DS access, and policy changes, attacks against Active Directory go completely undetected.

## Response

Enable audit policies for all critical security event categories in the GPO. Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration and enable both Success and Failure for: Account Logon, Logon/Logoff, Account Management, DS Access, and Policy Change.
