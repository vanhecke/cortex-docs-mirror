# Service execution via sc.exe

ID: analytics/service-execution-via-sc-exe
Severity: Informational
Type: analytics_bioc
MITRE: System Services: Service Execution (T1569.002)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Malicious Service Analytics

Sc.exe has the ability to start services on local and remote hosts. An attacker may abuse it to execute malicious services on a host.

## Goal

Execute commands and run code on local or remote hosts.

## Response

Check whether the service that was created via sc.exe is benign and if this was a desired behavior as part of its normal execution flow.
