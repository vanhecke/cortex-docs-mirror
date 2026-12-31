# Suspicious access of the System Management Container
Sev: Low
Tactic: Reconnaissance (TA0043)
Tech: Gather Victim Network Information (T1590)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Microsoft SCCM Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-access-of-the-system-management-container

## Description

A user accessed the System Management container, which may be an indication of a reconnaissance for site servers.

## Attacker's goals

An attacker is attempting to enumerate Microsoft Configuration Manager and identify accessible site servers.

## Investigative actions

Look for the suspicious LDAP query that may trigger this event. Check if the process executes LDAP search queries as part of its normal behavior. Investigate any other potentially suspicious behavior from the compromised user. Looking for suspicious activity or logins to the Microsoft Configuration Manager site server.
