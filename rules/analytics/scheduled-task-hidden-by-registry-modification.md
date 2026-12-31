# Scheduled Task hidden by registry modification
Sev: Low
Tactic: Stealth (TA0005); Defense Impairment (TA0112)
Tech: Modify Registry (T1112); Hide Artifacts (T1564)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/scheduled-task-hidden-by-registry-modification

## Description

Attackers may try to hide a Scheduled Task by deleting the Scheduled Task's software descriptor (SD) value in the registry.

## Attacker's goals

Adversaries may hide their malicious Scheduled Task to evade detection.

## Investigative actions

Check the appropriate Scheduled Task to verify its legitimacy. You can also check the executing executable to verify its purpose.
