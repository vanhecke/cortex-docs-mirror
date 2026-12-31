# PowerShell suspicious flags
Sev: Medium
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/powershell-suspicious-flags

## Description

Abbreviated flags in PowerShell indicate malicious intent.

## Attacker's goals

Run code to perform actions or download other malicious programs.

## Investigative actions

Check if the initiator process is malicious. Check for other operations by the PowerShell instance.

## Variations (fields that differ from the rule above)

### PowerShell suspicious flags by an AI agent
