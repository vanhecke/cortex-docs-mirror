# Uncommon Managed Object Format (MOF) compiler usage

ID: analytics/uncommon-managed-object-format-mof-compiler-usage
Severity: Informational
Type: analytics_bioc
MITRE: Event Triggered Execution: Windows Management Instrumentation Event Subscription (T1546.003)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

The mofcomp.exe WMI MOF compiled is used to compile code into the WMI repository that in turn may enable attackers to run scheduled or triggered code from the context of a Microsoft-signed binary.

## Goal

Run code via triggers from the context of the WMI executor.

## Response

Verify if the executing process is suspicious. Check if the MOF file being compiled has any malicious indicators within it.
