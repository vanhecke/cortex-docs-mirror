# Possible malicious .NET compilation started by a commonly abused process
Sev: Medium
Tactic: Stealth (TA0005)
Tech: Obfuscated Files or Information: Compile After Delivery (T1027.004)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-malicious-net-compilation-started-by-a-commonly-abused-process

## Description

Attackers may use csc.exe to compile payloads on a compromised machine.

## Attacker's goals

Compile payloads on the host to evade detection.

## Investigative actions

Investigate the payload being compiled. Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Possible malicious .NET compilation started by a commonly abused process by an AI agent
