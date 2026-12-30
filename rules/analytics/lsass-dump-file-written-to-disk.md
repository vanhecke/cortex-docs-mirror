# LSASS dump file written to disk

ID: analytics/lsass-dump-file-written-to-disk
Severity: Medium
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Dumping Lsass.exe (Local Security Authority Subsystem Service) memory to file allows attackers to later extract credentials from the memory dump.

## Goal

Attackers may try to extract OS credentials from the dumped Lsass.exe file.

## Response

Check the dumping process for more suspicious activity.
