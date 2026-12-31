# Suspicious PowerShell Command Line
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-powershell-command-line

## Description

Attackers often leverage PowerShell one-liners, in which PowerShell is executed with suspicious options on the command line.

## Attacker's goals

Gain code execution on the host.

## Investigative actions

Check whether the command line executed is benign or normal for the host and/or user performing it. For example, the command line may be an administrative script.

## Variations (fields that differ from the rule above)

### Suspicious PowerShell Command Line by an AI agent
