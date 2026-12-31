# Service execution via sc.exe
Sev: Informational
Tactic: Execution (TA0002)
Tech: System Services: Service Execution (T1569.002)
ReqData: XDR Agent
Tags: Malicious Service Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/service-execution-via-sc-exe

## Description

Sc.exe has the ability to start services on local and remote hosts. An attacker may abuse it to execute malicious services on a host.

## Attacker's goals

Execute commands and run code on local or remote hosts.

## Investigative actions

Check whether the service that was created via sc.exe is benign and if this was a desired behavior as part of its normal execution flow.
