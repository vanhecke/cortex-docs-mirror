# A user accessed multiple time-consuming websites

ID: analytics/a-user-accessed-multiple-time-consuming-websites
Severity: Informational
Type: analytics
MITRE: Search Open Websites/Domains (T1593)
Tactics: Reconnaissance (TA0043)
Data sources: Palo Alto Networks Firewall EAL Logs, Palo Alto Networks Firewall threat Logs, Palo Alto Networks Firewall EAL Logs, XDR Agent
Modules: Identity Threat Module, SaaS Threat Detection

A user was observed visiting multiple domains for personal reasons. Time theft happens when an employee is paid to work but did not actually work during that time. It might affect your business as it reduces the employee's efficiency.

## Goal

A user may utilize work time for personal reasons.

## Response

Investigate the domains accessed and how popular they are in the organization. Verify that the user is not part of a department that visits these websites as part of their daily operations.
