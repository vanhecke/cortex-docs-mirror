# User added SID History to an account

ID: analytics/user-added-sid-history-to-an-account
Severity: Informational
Type: analytics_bioc
MITRE: Access Token Manipulation: SID-History Injection (T1134.005)
Tactics: Privilege Escalation (TA0004), Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user added SID history to an account. This may be indicative of a user's migration between domains or a SID injection attack.

## Goal

Adversaries may use SID history to escalate privileges and bypass access controls.

## Response

Verify if migration between domains was involved. Search for suspicious actions by the user, such as forged Kerberos tickets.

## Variation 1: Suspicious SID History Addition

Name: Suspicious SID History Addition
Severity: Medium
Description: A user added SID history to an account. The account was not migrated between domains, which may indicate a SID injection attack.
