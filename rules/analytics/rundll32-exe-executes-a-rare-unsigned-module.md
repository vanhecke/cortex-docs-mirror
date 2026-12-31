# Rundll32.exe executes a rare unsigned module
Sev: Low
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Rundll32 (T1218.011)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rundll32-exe-executes-a-rare-unsigned-module

## Description

Rundll32.exe executes a rare unsigned module, which can indicate an attacker's malicious execution.

## Attacker's goals

Evading detections by running code from a signed Microsoft executable.

## Investigative actions

Check whether the loaded module with the corresponding hash is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Rundll32.exe executes a rare unsigned module with very high entropy
Sev: Medium

**Description:**
Rundll32.exe executes a rare unsigned module, which can indicate an attacker's malicious execution. The module executed by Rundll32 has very high entropy.

### Rundll32.exe executes a rare unsigned module with suspicious characteristics
Sev: Medium
