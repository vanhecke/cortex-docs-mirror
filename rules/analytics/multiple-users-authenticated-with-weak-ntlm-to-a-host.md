# Multiple users authenticated with weak NTLM to a host

ID: analytics/multiple-users-authenticated-with-weak-ntlm-to-a-host
Severity: Informational
Type: analytics
MITRE: Use Alternate Authentication Material (T1550)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Modules: Identity Analytics

Multiple user accounts authenticated to a host via NTLMv1 or LM authentication for the first time in the past 30 days. This may be a result of an NTLM downgrade attack A downgrade attack may force the client to authenticate with a weaker hash/protocol (such as NTLMv1 or even LM) instead of NTLMv2.

## Goal

The attacker attempts to gain access to the accounts.

## Response

Audit all login events with a weaker protocol and review any anomalous usage. Investigate the mentioned host for additional suspicious activity.
