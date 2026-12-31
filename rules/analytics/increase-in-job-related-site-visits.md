# Increase in Job-Related Site Visits
Sev: Informational
Tactic: Reconnaissance (TA0043)
Tech: Search Open Websites/Domains (T1593)
ReqData: Palo Alto Networks Firewall EAL Logs; Palo Alto Networks Firewall threat Logs; Palo Alto Networks Firewall EAL Logs; XDR Agent
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 1 Day
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/increase-in-job-related-site-visits

## Description

A user has visited multiple job-related sites in the past day.

## Attacker's goals

This may be an early indicator of an insider threat.

## Investigative actions

Investigate the domains accessed and how popular they are in the organization. Check how long the user has been part of the organization. Verify that the user is not part of a department that accesses job sites as part of daily operations.
