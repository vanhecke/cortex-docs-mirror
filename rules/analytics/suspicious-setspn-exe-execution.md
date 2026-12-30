# Suspicious setspn.exe execution

ID: analytics/suspicious-setspn-exe-execution
Severity: Low
Type: analytics_bioc
MITRE: Steal or Forge Kerberos Tickets (T1558)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

A Service Principal Name (SPN) is a unique identifier for a service, mapped to a specific account. Setspn.exe can be used to retrieve SPN information, which may indicate an attacker's attempt to "Kerberoast".

## Goal

Retrieving SPN information to perform related attacks like 'Kerberoast'.

## Response

Investigate the user who executed setspn.exe and find out if the act was malicious.
