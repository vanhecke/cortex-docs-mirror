# Executable created to disk by lsass.exe
Sev: Medium
Tactic: Stealth (TA0005)
Tech: Process Injection (T1055)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 6 Hours
src: analytics-alerts/alerts-by-name/executable-created-to-disk-by-lsass-exe

## Description

Lsass.exe does not normally create executables to disk. This activity was seen as part of several exploits, like EternalBlue and DoublePulsar, used during the WannaCry attacks.

## Attacker's goals

This activity was an important stage for several exploits.

## Investigative actions

Check the file that was written to the disk for malicious activities.
