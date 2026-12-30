# Multiple network-related alerts of different MITRE tactics on the same host

ID: analytics/multiple-network-related-alerts-of-different-mitre-tactics-on-the-same-host
Severity: Low
Type: analytics
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: Palo Alto Networks Platform Alerts
Tags: NDR Insights Analytics

Multiple alerts of different MITRE tactics were seen on the same host.

## Goal

Execute multiple covert actions to circumvent detection.

## Response

Investigate the source of all the linked alerts. Asses whether it looks like a threat actor executing multiple tactics.
