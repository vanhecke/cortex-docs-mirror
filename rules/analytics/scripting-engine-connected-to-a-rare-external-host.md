# Scripting engine connected to a rare external host

ID: analytics/scripting-engine-connected-to-a-rare-external-host
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071), Command and Scripting Interpreter (T1059)
Tactics: Command and Control (TA0011), Execution (TA0002)
Data sources: XDR Agent
Tags: EDR Windows C2 Analytics

Scripts connecting to external IP addresses may be sanctioned IT scripts. However, when those external IP addresses are only receiving connections from a few specific endpoints in the organization, these scripts may be an indicator of more suspicious activity. Security testers and adversaries use offensive frameworks that employ forms of scripting which result in this type of network activity.

## Goal

Connect to the attacker's Command and Control server.

## Response

Check the external address the process connects to. Fetch and investigate the executed script.

## Variation 1: Scripting engine failed to connect to a rare external host

Name: Scripting engine failed to connect to a rare external host
Severity: Informational

## Variation 2: Scripting engine with a modified image name connected to a rare external host

Name: Scripting engine with a modified image name connected to a rare external host
MITRE: Application Layer Protocol (T1071), Command and Scripting Interpreter (T1059), Masquerading (T1036)
Tactics: Command and Control (TA0011), Execution (TA0002), Stealth (TA0005)

## Variation 3: Windows LOLBIN scripting engine connected to a rare external host

Name: Windows LOLBIN scripting engine connected to a rare external host
Severity: Medium
