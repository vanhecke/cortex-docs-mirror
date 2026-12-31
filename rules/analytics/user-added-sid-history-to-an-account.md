# User added SID History to an account
Sev: Informational
Tactic: Privilege Escalation (TA0004); Stealth (TA0005)
Tech: Access Token Manipulation: SID-History Injection (T1134.005)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/user-added-sid-history-to-an-account

## Description

A user added SID history to an account. This may be indicative of a user's migration between domains or a SID injection attack.

## Attacker's goals

Adversaries may use SID history to escalate privileges and bypass access controls.

## Investigative actions

Verify if migration between domains was involved. Search for suspicious actions by the user, such as forged Kerberos tickets.

## Variations (fields that differ from the rule above)

### Suspicious SID History Addition
Sev: Medium

**Description:**
A user added SID history to an account. The account was not migrated between domains, which may indicate a SID injection attack.
