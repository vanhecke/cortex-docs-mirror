# LOLBIN process executed with a high integrity level

ID: analytics/lolbin-process-executed-with-a-high-integrity-level
Severity: Low
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism (T1548)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent

A process spawned a suspicious LOLBIN process with a higher/system integrity level. The LOLBIN process spawned with an uncommon command line. This may be an indication of malicious code execution to gain privileges.

## Goal

An attacker may attempt to gain higher privileges.

## Response

Check whether the command line executed is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if it's a legitimate process that is supposed to run with privileges.

## Variation 1: LOLBIN process executed with a high integrity level by a web server process or CGO

Name: LOLBIN process executed with a high integrity level by a web server process or CGO
Severity: Medium
Description: A process spawned a suspicious LOLBIN process with a higher/system integrity level by a web server process or CGO. The LOLBIN process spawned with an uncommon command line. This may be an indication of malicious code execution to gain privileges.
MITRE: Abuse Elevation Control Mechanism (T1548), External Remote Services (T1133), Server Software Component: Web Shell (T1505.003)
Tactics: Privilege Escalation (TA0004), Initial Access (TA0001), Persistence (TA0003)

## Variation 2: LOLBIN process executed with a high integrity level by an AI agent

Name: LOLBIN process executed with a high integrity level by an AI agent
