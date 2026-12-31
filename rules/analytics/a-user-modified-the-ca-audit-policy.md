# A user modified the CA audit policy
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools: Disable or Modify Windows Event Log (T1685.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-modified-the-ca-audit-policy

## Description

A user modified the CA audit policy. This may indicate that an attacker is attempting to cover their tracks before an AD CS attack.

## Attacker's goals

An attacker is attempting to cover their tracks before an AD CS attack.

## Investigative actions

Check the user account modifying the CA audit policy and verify its activity. Review AD CS logs to identify any unauthorized certificate issuances, modifications, or template changes. Examine recent activity from the user account, including logon patterns and privilege changes. Continue monitoring the account for any subsequent actions that may indicate suspicious behavior.
