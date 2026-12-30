# Multiple alerts of different MITRE tactics were seen

ID: analytics/multiple-alerts-of-different-mitre-tactics-were-seen
Severity: Low
Type: analytics
MITRE: User Execution (T1204), Native API (T1106)
Tactics: Execution (TA0002)
Data sources: Palo Alto Networks Platform Alerts

Multiple alerts of different MITRE tactics were seen on the same host under the same causality.

## Goal

Execute multiple covert actions to circumvent detection.

## Response

Investigate the causality of all the linked alerts. It is visible in the bottom of the causality page. Assess whether it looks like a threat actor executing multiple tactics.

## Variation 1: Multiple MITRE tactic alerts and offensive framework markers under a server

Name: Multiple MITRE tactic alerts and offensive framework markers under a server
Severity: High
Description: Multiple alerts of different MITRE tactics were seen on the same host under a web, application or database server causality, and the command lines show markers of an agentic offensive framework.
MITRE: Exploit Public-Facing Application (T1190), User Execution (T1204), Native API (T1106)
Tactics: Initial Access (TA0001), Execution (TA0002)

## Variation 2: Multiple alerts of different MITRE tactics under a server process

Name: Multiple alerts of different MITRE tactics under a server process
Severity: Medium
Description: Multiple alerts of different MITRE tactics were seen on the same host under a web, application or database server causality, and at least one alert is on a process other than the normal server compilation and helper processes.
MITRE: Exploit Public-Facing Application (T1190), User Execution (T1204), Native API (T1106)
Tactics: Initial Access (TA0001), Execution (TA0002)

## Variation 3: Multiple uncommon alerts of different MITRE tactics were seen

Name: Multiple uncommon alerts of different MITRE tactics were seen
Severity: Medium
Description: Several uncommon alerts of different MITRE tactics were seen on the same host under the same causality, and the causality process is not a common trusted application.
