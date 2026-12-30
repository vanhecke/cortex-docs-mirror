# Rare process spawned by srvany.exe

ID: analytics/rare-process-spawned-by-srvany-exe
Severity: Informational
Type: analytics_bioc
MITRE: System Services: Service Execution (T1569.002)
Tactics: Execution (TA0002)
Data sources: XDR Agent

Unusual process spawned by srvany.exe, which allows applications to run as services with system privileges, this might be an indication of malicious local or remote code execution.

## Goal

Execute malware on the host in a manner that doesn't leave event logs within the system.

## Response

Validate if the binary that srvany.exe executed is malicious. Track down the source of the srvany.exe binary and the executed process. Validate if this is a legitimate software installed by IT.
