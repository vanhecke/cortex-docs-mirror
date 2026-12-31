# Windows LOLBIN executable connected to a rare external host
Sev: Medium
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: XDR Agent
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/windows-lolbin-executable-connected-to-a-rare-external-host

## Description

Scripts connecting to external IP addresses may be sanctioned IT scripts. However, when those external IP addresses are only receiving connections from a few specific endpoints in the organization, these scripts may be an indicator of more suspicious activity. Security testers and adversaries use offensive frameworks that employ forms of scripting which result in this type of network activity.

## Attacker's goals

Connect to the attacker's Command and Control server.

## Investigative actions

Check the external address the process connects to.

## Variations (fields that differ from the rule above)

### Windows injected LOLBIN executable connected to a rare external host
Sev: High

**Description:**
Scripts connecting to external IP addresses may be sanctioned IT scripts. However, when those external IP addresses are only receiving connections from a few specific endpoints in the organization, these scripts may be an indicator of more suspicious activity. Security testers and adversaries use offensive frameworks that employ forms of scripting which result in this type of network activity. The outbound connection originated from an injected thread.

### Windows LOLBIN executable connected to a rare external host on a newly activated agent
Sev: Low

### Windows .NET/management runtime host LOLBIN executable connected to a rare external host
Sev: Low

### Windows LOLBIN executable connected to a rare external host under a common causality process
Sev: Low
