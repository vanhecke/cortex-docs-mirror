# Execution of masqueraded third-party utility

ID: analytics/execution-of-masqueraded-third-party-utility
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036), Masquerading: Rename Legitimate Utilities (T1036.003)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: EDR Windows Disguised Processes

An attacker may be trying to avoid detection of third-party utility execution by renaming it.

## Goal

Detection avoidance via file masquerading.

## Response

Check the process origin or whether it comes with any packages the user has used.

## Variation 1: Execution of masqueraded third-party automation utility

Name: Execution of masqueraded third-party automation utility
Severity: Medium

## Variation 2: Execution of significantly masqueraded third-party utility

Name: Execution of significantly masqueraded third-party utility
Severity: Low
