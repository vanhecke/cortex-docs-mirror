# LSASS dump file written to disk
Sev: Medium
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/lsass-dump-file-written-to-disk

## Description

Dumping Lsass.exe (Local Security Authority Subsystem Service) memory to file allows attackers to later extract credentials from the memory dump.

## Attacker's goals

Attackers may try to extract OS credentials from the dumped Lsass.exe file.

## Investigative actions

Check the dumping process for more suspicious activity.
