# Increase in Job-Related Site Visits

ID: analytics/increase-in-job-related-site-visits
Severity: Informational
Type: analytics
MITRE: Search Open Websites/Domains (T1593)
Tactics: Reconnaissance (TA0043)
Data sources: Palo Alto Networks Firewall EAL Logs, Palo Alto Networks Firewall threat Logs, Palo Alto Networks Firewall EAL Logs, XDR Agent
Modules: Identity Threat Module, SaaS Threat Detection

A user has visited multiple job-related sites in the past day.

## Goal

This may be an early indicator of an insider threat.

## Response

Investigate the domains accessed and how popular they are in the organization. Check how long the user has been part of the organization. Verify that the user is not part of a department that accesses job sites as part of daily operations.
