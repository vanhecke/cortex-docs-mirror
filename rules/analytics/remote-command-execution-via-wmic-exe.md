# Remote command execution via wmic.exe
Sev: Low
Tactic: Execution (TA0002)
Tech: Windows Management Instrumentation (T1047)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/remote-command-execution-via-wmic-exe

## Description

Remote command execution using the Windows Management Instrumentation command-line tool.

## Attacker's goals

The attacker is expanding his reach into your network by executing commands on a remote endpoint.

## Investigative actions

Examine Alert Details > Overview to identify the source endpoint, process running the command execution, process owner, and execution destination.

## Variations (fields that differ from the rule above)

### Remote command execution via wmic.exe by an AI agent
Sev: Medium

### Remote command execution via wmic.exe
Sev: Medium
