# A user authenticated with weak NTLM to multiple hosts
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material (T1550)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-authenticated-with-weak-ntlm-to-multiple-hosts

## Description

A user account authenticated to multiple hosts via NTLMv1 or LM authentication for the first time in the past 30 days.

## Attacker's goals

The attacker attempts to gain access to the accounts.

## Investigative actions

Audit all login events with a weaker protocol and review any anomalous usage. Investigate the mentioned user for additional suspicious activity.
