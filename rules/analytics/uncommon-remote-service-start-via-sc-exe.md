# Uncommon remote service start via sc.exe
Sev: Low
Tactic: Execution (TA0002)
Tech: System Services: Service Execution (T1569.002)
ReqData: XDR Agent
Tags: Malicious Service Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-remote-service-start-via-sc-exe

## Description

The Service Control command (sc.exe) is used to create, start, stop, query, or delete Windows services. Adversaries may attempt to use the command to execute and persist a binary, command, or script.

## Attacker's goals

The Service Control command is used to create, start, stop, query, or delete Windows services. Attackers can use the command to attempt to execute and persist a binary, command, or script.

## Investigative actions

Check whether the executed process is benign and if this was desired behavior as part of its normal execution flow. Check the remote host for any evidence of the executed service and investigate it.
