# Unusual weak authentication by user
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material (T1550)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-weak-authentication-by-user

## Description

A user account authenticated to a host via NTLMv1 or LM authentication for the first time in the past 30 days. This may be indicative of an NTLM downgrade attack A downgrade attack may force the client to authenticate with a weaker hash/protocol (such as NTLMv1 or even LM) instead of NTLMv2.

## Attacker's goals

The attacker attempts to gain access to the accounts.

## Investigative actions

Audit all login events with a weaker protocol and review any anomalous usage.
