# PowerShell runs suspicious base64-encoded commands
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/powershell-runs-suspicious-base64-encoded-commands

## Description

Running PowerShell with a base64-encoded payload in the command line is often used by attackers to evade detection.

## Attacker's goals

Run code to perform actions or download other malicious programs.

## Investigative actions

Check if the initiator process is malicious. Check for other operations by the PowerShell instance.

## Variations (fields that differ from the rule above)

### PowerShell runs rare base64-encoded command via remote causality actor
Sev: Medium

### PowerShell runs rare base64-encoded command by windows built-in scripting engine
Sev: High

### PowerShell runs suspicious base64-encoded commands by an AI agent
