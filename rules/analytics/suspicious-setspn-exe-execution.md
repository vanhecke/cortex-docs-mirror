# Suspicious setspn.exe execution
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Kerberos Tickets (T1558)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-setspn-exe-execution

## Description

A Service Principal Name (SPN) is a unique identifier for a service, mapped to a specific account. Setspn.exe can be used to retrieve SPN information, which may indicate an attacker's attempt to "Kerberoast".

## Attacker's goals

Retrieving SPN information to perform related attacks like 'Kerberoast'.

## Investigative actions

Investigate the user who executed setspn.exe and find out if the act was malicious.
