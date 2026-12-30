# Rundll32.exe executes a rare unsigned module

ID: analytics/rundll32-exe-executes-a-rare-unsigned-module
Severity: Low
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Rundll32 (T1218.011)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

Rundll32.exe executes a rare unsigned module, which can indicate an attacker's malicious execution.

## Goal

Evading detections by running code from a signed Microsoft executable.

## Response

Check whether the loaded module with the corresponding hash is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Rundll32.exe executes a rare unsigned module with very high entropy

Name: Rundll32.exe executes a rare unsigned module with very high entropy
Severity: Medium
Description: Rundll32.exe executes a rare unsigned module, which can indicate an attacker's malicious execution. The module executed by Rundll32 has very high entropy.

## Variation 2: Rundll32.exe executes a rare unsigned module with suspicious characteristics

Name: Rundll32.exe executes a rare unsigned module with suspicious characteristics
Severity: Medium
