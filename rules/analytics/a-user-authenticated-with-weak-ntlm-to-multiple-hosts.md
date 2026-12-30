# A user authenticated with weak NTLM to multiple hosts

ID: analytics/a-user-authenticated-with-weak-ntlm-to-multiple-hosts
Severity: Informational
Type: analytics
MITRE: Use Alternate Authentication Material (T1550)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Modules: Identity Analytics

A user account authenticated to multiple hosts via NTLMv1 or LM authentication for the first time in the past 30 days.

## Goal

The attacker attempts to gain access to the accounts.

## Response

Audit all login events with a weaker protocol and review any anomalous usage. Investigate the mentioned user for additional suspicious activity.
