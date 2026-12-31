# Mshta.exe spawns from a browser process
Sev: Low
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Mshta (T1218.005)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mshta-exe-spawns-from-a-browser-process

## Description

Mshta is the Microsoft HTML Application Host. It executes HTML applications on Windows. Detected when a browser process has spawned mshta, which can be a potential attack vector.

## Attacker's goals

Execute malicious code through system binary proxy execution to bypass application controls and security monitoring.

## Investigative actions

Examine the command line arguments passed to mshta for suspicious URLs or file paths. Check the browser process that spawned mshta for signs of compromise. Review network connections around the time of execution. Analyze any HTML applications (.hta files) that may have been executed.

## Variations (fields that differ from the rule above)

### Mshta.exe spawns from a browser process that executes a script from a URL
Sev: Medium
