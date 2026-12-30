# Machine account was added to a domain admins group

ID: analytics/machine-account-was-added-to-a-domain-admins-group
Severity: Medium
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

A machine account was added to a domain admins group.

## Goal

Privilege escalation using a valid account.

## Response

Check the user who added the account to the group and verify its activity.
