# Suspicious modification of the AdminSDHolder's ACL
Sev: Low
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-modification-of-the-adminsdholder-s-acl

## Description

A user modified the AdminSDHolder ACL, which may be an indication of a privilege escalation attack.

## Attacker's goals

Attackers attempt to obtain full control privileges and then move laterally.

## Investigative actions

Check if a new user was added to the AdminSDHolder object. Check if a suspicious user account was recently created. Check if a user was added to a privileged group (e.g. Domain Admins). Investigate any other potentially suspicious behavior from the compromised user. Search for actions that may trigger SDProp, such as modifying the registry or executing an LDAP query.
