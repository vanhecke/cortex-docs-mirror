# WmiPrvSe.exe Rare Child Command Line
Sev: Low
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Remote Services (T1021); Remote Services: Windows Remote Management (T1021.006); Windows Management Instrumentation (T1047)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/wmiprvse-exe-rare-child-command-line

## Description

A remote WMI command executed a binary proxy, the Windows Management Instrumentation (WMI) Provider Host wmiprvse.exe, which executed a rare child command line. Executing a rare child process can be an indication of remote code execution abuse by an attacker.

## Attacker's goals

Gain code execution on a remote host.

## Investigative actions

Investigate the processes being spawned from WmiPrvse.exe on the host for malicious indicators. Correlate the RPC call from the source host and understand what initiated it.

## Variations (fields that differ from the rule above)

### WmiPrvSe.exe Rare Child Command Line
Sev: Medium
