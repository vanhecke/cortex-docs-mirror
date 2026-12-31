# PowerShell Initiates a Network Connection to GitHub
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: Palo Alto Networks Url Logs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/powershell-initiates-a-network-connection-to-github

## Description

PowerShell initiates a Network Connection to GitHub with an uncommon command line. This may have legitimate uses, but this technique is frequently used by attackers to serve malicious payloads.

## Attacker's goals

Download a second stage payload for execution.

## Investigative actions

Check if the initiator process is malicious. Check for additional file/network operations by the same PowerShell instance.
