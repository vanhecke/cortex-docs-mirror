# Scripting engine connected to a rare external host
Sev: Low
Tactic: Command and Control (TA0011); Execution (TA0002)
Tech: Application Layer Protocol (T1071); Command and Scripting Interpreter (T1059)
ReqData: XDR Agent
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/scripting-engine-connected-to-a-rare-external-host

## Description

Scripts connecting to external IP addresses may be sanctioned IT scripts. However, when those external IP addresses are only receiving connections from a few specific endpoints in the organization, these scripts may be an indicator of more suspicious activity. Security testers and adversaries use offensive frameworks that employ forms of scripting which result in this type of network activity.

## Attacker's goals

Connect to the attacker's Command and Control server.

## Investigative actions

Check the external address the process connects to. Fetch and investigate the executed script.

## Variations (fields that differ from the rule above)

### Scripting engine failed to connect to a rare external host
Sev: Informational

### Scripting engine with a modified image name connected to a rare external host
Tactic: Command and Control (TA0011); Execution (TA0002); Stealth (TA0005)
Tech: Application Layer Protocol (T1071); Command and Scripting Interpreter (T1059); Masquerading (T1036)

### Windows LOLBIN scripting engine connected to a rare external host
Sev: Medium
