# A user modified the CA audit policy

ID: analytics/a-user-modified-the-ca-audit-policy
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools: Disable or Modify Windows Event Log (T1685.001)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A user modified the CA audit policy. This may indicate that an attacker is attempting to cover their tracks before an AD CS attack.

## Goal

An attacker is attempting to cover their tracks before an AD CS attack.

## Response

Check the user account modifying the CA audit policy and verify its activity. Review AD CS logs to identify any unauthorized certificate issuances, modifications, or template changes. Examine recent activity from the user account, including logon patterns and privilege changes. Continue monitoring the account for any subsequent actions that may indicate suspicious behavior.
