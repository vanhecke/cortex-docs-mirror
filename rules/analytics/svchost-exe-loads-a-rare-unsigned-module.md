# Svchost.exe loads a rare unsigned module

ID: analytics/svchost-exe-loads-a-rare-unsigned-module
Severity: Low
Type: analytics_bioc
MITRE: Masquerading: Masquerade Task or Service (T1036.004), Create or Modify System Process: Windows Service (T1543.003)
Tactics: Stealth (TA0005), Persistence (TA0003)
Data sources: XDR Agent
Tags: Malicious Service Analytics

Svchost.exe loads a rare unsigned module, which can indicate an attacker's malicious service execution.

## Goal

Evading detections by running code from a signed Microsoft executable.

## Response

Check whether the loaded module with the corresponding hash is benign and if this was a desired behavior as part of its normal execution flow. Go to the 'Services' registry key and investigate its sub keys to find the service associated with the loaded dll.
