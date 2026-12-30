# Windows LOLBIN executable connected to a rare external host

ID: analytics/windows-lolbin-executable-connected-to-a-rare-external-host
Severity: Medium
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: EDR Windows C2 Analytics

Scripts connecting to external IP addresses may be sanctioned IT scripts. However, when those external IP addresses are only receiving connections from a few specific endpoints in the organization, these scripts may be an indicator of more suspicious activity. Security testers and adversaries use offensive frameworks that employ forms of scripting which result in this type of network activity.

## Goal

Connect to the attacker's Command and Control server.

## Response

Check the external address the process connects to.

## Variation 1: Windows injected LOLBIN executable connected to a rare external host

Name: Windows injected LOLBIN executable connected to a rare external host
Severity: High
Description: Scripts connecting to external IP addresses may be sanctioned IT scripts. However, when those external IP addresses are only receiving connections from a few specific endpoints in the organization, these scripts may be an indicator of more suspicious activity. Security testers and adversaries use offensive frameworks that employ forms of scripting which result in this type of network activity. The outbound connection originated from an injected thread.

## Variation 2: Windows LOLBIN executable connected to a rare external host on a newly activated agent

Name: Windows LOLBIN executable connected to a rare external host on a newly activated agent
Severity: Low

## Variation 3: Windows .NET/management runtime host LOLBIN executable connected to a rare external host

Name: Windows .NET/management runtime host LOLBIN executable connected to a rare external host
Severity: Low

## Variation 4: Windows LOLBIN executable connected to a rare external host under a common causality process

Name: Windows LOLBIN executable connected to a rare external host under a common causality process
Severity: Low
