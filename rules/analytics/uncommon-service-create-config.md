# Uncommon Service Create/Config
Sev: Medium
Tactic: Execution (TA0002)
Tech: System Services: Service Execution (T1569.002)
ReqData: XDR Agent
Tags: Malicious Service Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/uncommon-service-create-config

## Description

The Service Control command (sc.exe) is used to create, start, stop, query, or delete Windows services. Adversaries may attempt to use the command to execute and persist a binary, command, or script.

## Attacker's goals

Evading security controls and possibly persisting malware.

## Investigative actions

Check whether the service created, or the configuration change to an existing service, is benign or normal for the host and/or user performing it.
