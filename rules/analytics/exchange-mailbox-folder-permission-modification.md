# Exchange mailbox folder permission modification

ID: analytics/exchange-mailbox-folder-permission-modification
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Email Delegate Permissions (T1098.002)
Tactics: Persistence (TA0003)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user modified permissions to an Exchange mailbox folder.

## Goal

An attacker may add permissions to a mailbox folder for persistence reasons. For instance, an attacker may assign the Default or Anonymous user permissions. This will allow them to maintain persistent access to the mailbox folder, which may lead to exfiltration of the messages.

## Response

Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Investigate the IP address associated with the activity. Follow further actions done by the account. Look for unusual email patterns from the affected mailbox (e.g. unusual email contents). Check for abnormal Azure AD non-interactive logins by the user. Monitor for changes that may indicate excessively broad permissions.

## Variation 1: Exchange mailbox folder permission modification for a default user

Name: Exchange mailbox folder permission modification for a default user
Severity: Low
Description: A user modified permissions to an Exchange mailbox folder. The user granted the permission is a default user, which effectively grants the permission to any user.
