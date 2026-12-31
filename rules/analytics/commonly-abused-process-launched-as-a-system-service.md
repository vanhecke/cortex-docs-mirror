# Commonly abused process launched as a system service
Sev: Informational
Tactic: Execution (TA0002)
Tech: System Services: Service Execution (T1569.002)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/commonly-abused-process-launched-as-a-system-service

## Description

This commonly abused host process has been launched by a services.exe parent, indicating it has been installed as a system service. This behavior can have legitimate uses, but often used by malware as a persistence mechanism.

## Attacker's goals

Attackers may use services to persist or execute commands on remote hosts.

## Investigative actions

Check whether additional malicious commands were executed from the same process. Verify if the command-line seems suspicious or contains malicious indicators.
