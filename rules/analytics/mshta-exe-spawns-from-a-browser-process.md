# Mshta.exe spawns from a browser process

ID: analytics/mshta-exe-spawns-from-a-browser-process
Severity: Low
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Mshta (T1218.005)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

Mshta is the Microsoft HTML Application Host. It executes HTML applications on Windows. Detected when a browser process has spawned mshta, which can be a potential attack vector.

## Goal

Execute malicious code through system binary proxy execution to bypass application controls and security monitoring.

## Response

Examine the command line arguments passed to mshta for suspicious URLs or file paths. Check the browser process that spawned mshta for signs of compromise. Review network connections around the time of execution. Analyze any HTML applications (.hta files) that may have been executed.

## Variation 1: Mshta.exe spawns from a browser process that executes a script from a URL

Name: Mshta.exe spawns from a browser process that executes a script from a URL
Severity: Medium
