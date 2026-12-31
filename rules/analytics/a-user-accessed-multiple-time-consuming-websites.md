# A user accessed multiple time-consuming websites
Sev: Informational
Tactic: Reconnaissance (TA0043)
Tech: Search Open Websites/Domains (T1593)
ReqData: Palo Alto Networks Firewall EAL Logs; Palo Alto Networks Firewall threat Logs; Palo Alto Networks Firewall EAL Logs; XDR Agent
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 12 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-accessed-multiple-time-consuming-websites

## Description

A user was observed visiting multiple domains for personal reasons. Time theft happens when an employee is paid to work but did not actually work during that time. It might affect your business as it reduces the employee's efficiency.

## Attacker's goals

A user may utilize work time for personal reasons.

## Investigative actions

Investigate the domains accessed and how popular they are in the organization. Verify that the user is not part of a department that visits these websites as part of their daily operations.
