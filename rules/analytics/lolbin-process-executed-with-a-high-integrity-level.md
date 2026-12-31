# LOLBIN process executed with a high integrity level
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism (T1548)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/lolbin-process-executed-with-a-high-integrity-level

## Description

A process spawned a suspicious LOLBIN process with a higher/system integrity level. The LOLBIN process spawned with an uncommon command line. This may be an indication of malicious code execution to gain privileges.

## Attacker's goals

An attacker may attempt to gain higher privileges.

## Investigative actions

Check whether the command line executed is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if it's a legitimate process that is supposed to run with privileges.

## Variations (fields that differ from the rule above)

### LOLBIN process executed with a high integrity level by a web server process or CGO
Sev: Medium
Tactic: Privilege Escalation (TA0004); Initial Access (TA0001); Persistence (TA0003)
Tech: Abuse Elevation Control Mechanism (T1548); External Remote Services (T1133); Server Software Component: Web Shell (T1505.003)

**Description:**
A process spawned a suspicious LOLBIN process with a higher/system integrity level by a web server process or CGO. The LOLBIN process spawned with an uncommon command line. This may be an indication of malicious code execution to gain privileges.

### LOLBIN process executed with a high integrity level by an AI agent
