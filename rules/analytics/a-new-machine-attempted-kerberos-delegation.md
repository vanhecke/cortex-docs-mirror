# A new machine attempted Kerberos delegation
Sev: Medium
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism (T1548)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 12 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-new-machine-attempted-kerberos-delegation

## Description

A newly created machine attempted to perform a Kerberos delegation. This suspicious activity might indicate a Kerberos relay attack.

## Attacker's goals

Elevate privileges from standard domain user to system.

## Investigative actions

Check for any other suspicious activity related to the machine involved in the alert. Look for a new machine that was added to the domain.
