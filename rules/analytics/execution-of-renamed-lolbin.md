# Execution of renamed lolbin
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading (T1036); Masquerading: Rename Legitimate Utilities (T1036.003)
ReqData: XDR Agent
Tags: EDR Windows Disguised Processes
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/execution-of-renamed-lolbin

## Description

An attacker may be trying to avoid detection of lolbin's execution using a renamed lolbin.

## Attacker's goals

Detection avoidance via file rename.

## Investigative actions

Check the lolbin's origin or whether it comes with any packages the user has used.

## Variations (fields that differ from the rule above)

### Execution of significantly renamed lolbin by an AI agent
Sev: Medium

### Execution of significantly renamed lolbin
Sev: Medium
