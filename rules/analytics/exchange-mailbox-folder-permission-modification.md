# Exchange mailbox folder permission modification
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Email Delegate Permissions (T1098.002)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-mailbox-folder-permission-modification

## Description

A user modified permissions to an Exchange mailbox folder.

## Attacker's goals

An attacker may add permissions to a mailbox folder for persistence reasons. For instance, an attacker may assign the Default or Anonymous user permissions. This will allow them to maintain persistent access to the mailbox folder, which may lead to exfiltration of the messages.

## Investigative actions

Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Investigate the IP address associated with the activity. Follow further actions done by the account. Look for unusual email patterns from the affected mailbox (e.g. unusual email contents). Check for abnormal Azure AD non-interactive logins by the user. Monitor for changes that may indicate excessively broad permissions.

## Variations (fields that differ from the rule above)

### Exchange mailbox folder permission modification for a default user
Sev: Low

**Description:**
A user modified permissions to an Exchange mailbox folder. The user granted the permission is a default user, which effectively grants the permission to any user.
