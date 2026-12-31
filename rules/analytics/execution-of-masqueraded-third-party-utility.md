# Execution of masqueraded third-party utility
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading (T1036); Masquerading: Rename Legitimate Utilities (T1036.003)
ReqData: XDR Agent
Tags: EDR Windows Disguised Processes
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/execution-of-masqueraded-third-party-utility

## Description

An attacker may be trying to avoid detection of third-party utility execution by renaming it.

## Attacker's goals

Detection avoidance via file masquerading.

## Investigative actions

Check the process origin or whether it comes with any packages the user has used.

## Variations (fields that differ from the rule above)

### Execution of masqueraded third-party automation utility
Sev: Medium

### Execution of significantly masqueraded third-party utility
Sev: Low
