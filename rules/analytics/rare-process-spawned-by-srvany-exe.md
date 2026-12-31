# Rare process spawned by srvany.exe
Sev: Informational
Tactic: Execution (TA0002)
Tech: System Services: Service Execution (T1569.002)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/rare-process-spawned-by-srvany-exe

## Description

Unusual process spawned by srvany.exe, which allows applications to run as services with system privileges, this might be an indication of malicious local or remote code execution.

## Attacker's goals

Execute malware on the host in a manner that doesn't leave event logs within the system.

## Investigative actions

Validate if the binary that srvany.exe executed is malicious. Track down the source of the srvany.exe binary and the executed process. Validate if this is a legitimate software installed by IT.
