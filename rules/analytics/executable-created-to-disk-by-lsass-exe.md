# Executable created to disk by lsass.exe

ID: analytics/executable-created-to-disk-by-lsass-exe
Severity: Medium
Type: analytics_bioc
MITRE: Process Injection (T1055)
Tactics: Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Lsass.exe does not normally create executables to disk. This activity was seen as part of several exploits, like EternalBlue and DoublePulsar, used during the WannaCry attacks.

## Goal

This activity was an important stage for several exploits.

## Response

Check the file that was written to the disk for malicious activities.
