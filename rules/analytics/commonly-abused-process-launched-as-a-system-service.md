# Commonly abused process launched as a system service

ID: analytics/commonly-abused-process-launched-as-a-system-service
Severity: Informational
Type: analytics_bioc
MITRE: System Services: Service Execution (T1569.002)
Tactics: Execution (TA0002)
Data sources: XDR Agent

This commonly abused host process has been launched by a services.exe parent, indicating it has been installed as a system service. This behavior can have legitimate uses, but often used by malware as a persistence mechanism.

## Goal

Attackers may use services to persist or execute commands on remote hosts.

## Response

Check whether additional malicious commands were executed from the same process. Verify if the command-line seems suspicious or contains malicious indicators.
