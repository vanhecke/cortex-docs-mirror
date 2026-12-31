# Uncommon Managed Object Format (MOF) compiler usage
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Event Triggered Execution: Windows Management Instrumentation Event Subscription (T1546.003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/uncommon-managed-object-format-mof-compiler-usage

## Description

The mofcomp.exe WMI MOF compiled is used to compile code into the WMI repository that in turn may enable attackers to run scheduled or triggered code from the context of a Microsoft-signed binary.

## Attacker's goals

Run code via triggers from the context of the WMI executor.

## Investigative actions

Verify if the executing process is suspicious. Check if the MOF file being compiled has any malicious indicators within it.
