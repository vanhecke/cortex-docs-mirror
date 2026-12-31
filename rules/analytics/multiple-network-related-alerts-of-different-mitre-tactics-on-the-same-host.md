# Multiple network-related alerts of different MITRE tactics on the same host
Sev: Low
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: Palo Alto Networks Platform Alerts
Tags: NDR Insights Analytics
ActP: 14 Days
TestP: 1 Day
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-network-related-alerts-of-different-mitre-tactics-on-the-same-host

## Description

Multiple alerts of different MITRE tactics were seen on the same host.

## Attacker's goals

Execute multiple covert actions to circumvent detection.

## Investigative actions

Investigate the source of all the linked alerts. Asses whether it looks like a threat actor executing multiple tactics.
