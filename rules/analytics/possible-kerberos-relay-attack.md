# Possible Kerberos relay attack

ID: analytics/possible-kerberos-relay-attack
Severity: Low
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism (T1548)
Tactics: Privilege Escalation (TA0004)
Data sources: Windows Event Collector, XDR Agent

A suspicious local network login was observed, which might indicate on Kerberos relay attack. This attack can lead to privilege escalation by obtaining system privileges on the target.

## Goal

An attacker is attempting to elevate its privileges on the machine.

## Response

Check for any other suspicious activity related to the host involved in the alert. Look for a new machine that was added to the domain.
