# Suspicious modification of the AdminSDHolder's ACL

ID: analytics/suspicious-modification-of-the-adminsdholder-s-acl
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user modified the AdminSDHolder ACL, which may be an indication of a privilege escalation attack.

## Goal

Attackers attempt to obtain full control privileges and then move laterally.

## Response

Check if a new user was added to the AdminSDHolder object. Check if a suspicious user account was recently created. Check if a user was added to a privileged group (e.g. Domain Admins). Investigate any other potentially suspicious behavior from the compromised user. Search for actions that may trigger SDProp, such as modifying the registry or executing an LDAP query.
