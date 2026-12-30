# Suspicious access of the System Management Container

ID: analytics/suspicious-access-of-the-system-management-container
Severity: Low
Type: analytics_bioc
MITRE: Gather Victim Network Information (T1590)
Tactics: Reconnaissance (TA0043)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Microsoft SCCM Analytics

A user accessed the System Management container, which may be an indication of a reconnaissance for site servers.

## Goal

An attacker is attempting to enumerate Microsoft Configuration Manager and identify accessible site servers.

## Response

Look for the suspicious LDAP query that may trigger this event. Check if the process executes LDAP search queries as part of its normal behavior. Investigate any other potentially suspicious behavior from the compromised user. Looking for suspicious activity or logins to the Microsoft Configuration Manager site server.
