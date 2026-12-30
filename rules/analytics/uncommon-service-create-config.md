# Uncommon Service Create/Config

ID: analytics/uncommon-service-create-config
Severity: Medium
Type: analytics_bioc
MITRE: System Services: Service Execution (T1569.002)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Malicious Service Analytics

The Service Control command (sc.exe) is used to create, start, stop, query, or delete Windows services. Adversaries may attempt to use the command to execute and persist a binary, command, or script.

## Goal

Evading security controls and possibly persisting malware.

## Response

Check whether the service created, or the configuration change to an existing service, is benign or normal for the host and/or user performing it.
