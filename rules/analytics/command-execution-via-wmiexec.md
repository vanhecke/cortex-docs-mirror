# Command execution via wmiexec
Sev: Informational
Tactic: Execution (TA0002)
Tech: Windows Management Instrumentation (T1047)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/command-execution-via-wmiexec

## Description

Attackers may use WMI to execute commands on the target host.

## Attacker's goals

Execute commands on the victim host.

## Investigative actions

Correlate the RPC call from the source host and understand which process initiated it.
