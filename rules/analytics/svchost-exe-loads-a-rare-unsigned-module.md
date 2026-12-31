# Svchost.exe loads a rare unsigned module
Sev: Low
Tactic: Stealth (TA0005); Persistence (TA0003)
Tech: Masquerading: Masquerade Task or Service (T1036.004); Create or Modify System Process: Windows Service (T1543.003)
ReqData: XDR Agent
Tags: Malicious Service Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/svchost-exe-loads-a-rare-unsigned-module

## Description

Svchost.exe loads a rare unsigned module, which can indicate an attacker's malicious service execution.

## Attacker's goals

Evading detections by running code from a signed Microsoft executable.

## Investigative actions

Check whether the loaded module with the corresponding hash is benign and if this was a desired behavior as part of its normal execution flow. Go to the 'Services' registry key and investigate its sub keys to find the service associated with the loaded dll.
