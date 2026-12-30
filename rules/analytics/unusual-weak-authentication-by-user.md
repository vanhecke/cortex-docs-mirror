# Unusual weak authentication by user

ID: analytics/unusual-weak-authentication-by-user
Severity: Informational
Type: analytics_bioc
MITRE: Use Alternate Authentication Material (T1550)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Modules: Identity Analytics

A user account authenticated to a host via NTLMv1 or LM authentication for the first time in the past 30 days. This may be indicative of an NTLM downgrade attack A downgrade attack may force the client to authenticate with a weaker hash/protocol (such as NTLMv1 or even LM) instead of NTLMv2.

## Goal

The attacker attempts to gain access to the accounts.

## Response

Audit all login events with a weaker protocol and review any anomalous usage.
