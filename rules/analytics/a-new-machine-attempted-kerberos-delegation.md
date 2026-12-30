# A new machine attempted Kerberos delegation

ID: analytics/a-new-machine-attempted-kerberos-delegation
Severity: Medium
Type: analytics
MITRE: Abuse Elevation Control Mechanism (T1548)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A newly created machine attempted to perform a Kerberos delegation. This suspicious activity might indicate a Kerberos relay attack.

## Goal

Elevate privileges from standard domain user to system.

## Response

Check for any other suspicious activity related to the machine involved in the alert. Look for a new machine that was added to the domain.
