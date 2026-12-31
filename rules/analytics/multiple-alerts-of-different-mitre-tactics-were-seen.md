# Multiple alerts of different MITRE tactics were seen
Sev: Low
Tactic: Execution (TA0002)
Tech: User Execution (T1204); Native API (T1106)
ReqData: Palo Alto Networks Platform Alerts
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-alerts-of-different-mitre-tactics-were-seen

## Description

Multiple alerts of different MITRE tactics were seen on the same host under the same causality.

## Attacker's goals

Execute multiple covert actions to circumvent detection.

## Investigative actions

Investigate the causality of all the linked alerts. It is visible in the bottom of the causality page. Assess whether it looks like a threat actor executing multiple tactics.

## Variations (fields that differ from the rule above)

### Multiple MITRE tactic alerts and offensive framework markers under a server
Sev: High
Tactic: Initial Access (TA0001); Execution (TA0002)
Tech: Exploit Public-Facing Application (T1190); User Execution (T1204); Native API (T1106)

**Description:**
Multiple alerts of different MITRE tactics were seen on the same host under a web, application or database server causality, and the command lines show markers of an agentic offensive framework.

### Multiple alerts of different MITRE tactics under a server process
Sev: Medium
Tactic: Initial Access (TA0001); Execution (TA0002)
Tech: Exploit Public-Facing Application (T1190); User Execution (T1204); Native API (T1106)

**Description:**
Multiple alerts of different MITRE tactics were seen on the same host under a web, application or database server causality, and at least one alert is on a process other than the normal server compilation and helper processes.

### Multiple uncommon alerts of different MITRE tactics were seen
Sev: Medium

**Description:**
Several uncommon alerts of different MITRE tactics were seen on the same host under the same causality, and the causality process is not a common trusted application.
