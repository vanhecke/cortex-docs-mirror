# WmiPrvSe.exe Rare Child Command Line

ID: analytics/wmiprvse-exe-rare-child-command-line
Severity: Low
Type: analytics_bioc
MITRE: Remote Services (T1021), Remote Services: Windows Remote Management (T1021.006), Windows Management Instrumentation (T1047)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: XDR Agent

A remote WMI command executed a binary proxy, the Windows Management Instrumentation (WMI) Provider Host wmiprvse.exe, which executed a rare child command line. Executing a rare child process can be an indication of remote code execution abuse by an attacker.

## Goal

Gain code execution on a remote host.

## Response

Investigate the processes being spawned from WmiPrvse.exe on the host for malicious indicators. Correlate the RPC call from the source host and understand what initiated it.

## Variation 1: WmiPrvSe.exe Rare Child Command Line

Severity: Medium
