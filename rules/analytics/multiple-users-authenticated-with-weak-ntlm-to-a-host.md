# Multiple users authenticated with weak NTLM to a host
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material (T1550)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-users-authenticated-with-weak-ntlm-to-a-host

## Description

Multiple user accounts authenticated to a host via NTLMv1 or LM authentication for the first time in the past 30 days. This may be a result of an NTLM downgrade attack A downgrade attack may force the client to authenticate with a weaker hash/protocol (such as NTLMv1 or even LM) instead of NTLMv2.

## Attacker's goals

The attacker attempts to gain access to the accounts.

## Investigative actions

Audit all login events with a weaker protocol and review any anomalous usage. Investigate the mentioned host for additional suspicious activity.
