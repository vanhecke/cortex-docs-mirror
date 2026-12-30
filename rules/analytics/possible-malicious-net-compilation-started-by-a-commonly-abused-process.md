# Possible malicious .NET compilation started by a commonly abused process

ID: analytics/possible-malicious-net-compilation-started-by-a-commonly-abused-process
Severity: Medium
Type: analytics_bioc
MITRE: Obfuscated Files or Information: Compile After Delivery (T1027.004)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Attackers may use csc.exe to compile payloads on a compromised machine.

## Goal

Compile payloads on the host to evade detection.

## Response

Investigate the payload being compiled. Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Possible malicious .NET compilation started by a commonly abused process by an AI agent

Name: Possible malicious .NET compilation started by a commonly abused process by an AI agent
