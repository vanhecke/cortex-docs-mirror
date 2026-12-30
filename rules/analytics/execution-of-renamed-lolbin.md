# Execution of renamed lolbin

ID: analytics/execution-of-renamed-lolbin
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036), Masquerading: Rename Legitimate Utilities (T1036.003)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: EDR Windows Disguised Processes

An attacker may be trying to avoid detection of lolbin's execution using a renamed lolbin.

## Goal

Detection avoidance via file rename.

## Response

Check the lolbin's origin or whether it comes with any packages the user has used.

## Variation 1: Execution of significantly renamed lolbin by an AI agent

Name: Execution of significantly renamed lolbin by an AI agent
Severity: Medium

## Variation 2: Execution of significantly renamed lolbin

Name: Execution of significantly renamed lolbin
Severity: Medium
