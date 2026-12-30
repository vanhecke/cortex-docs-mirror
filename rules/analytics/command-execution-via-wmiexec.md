# Command execution via wmiexec

ID: analytics/command-execution-via-wmiexec
Severity: Informational
Type: analytics_bioc
MITRE: Windows Management Instrumentation (T1047)
Tactics: Execution (TA0002)
Data sources: XDR Agent

Attackers may use WMI to execute commands on the target host.

## Goal

Execute commands on the victim host.

## Response

Correlate the RPC call from the source host and understand which process initiated it.
