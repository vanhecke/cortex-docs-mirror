# A compiled HTML help file wrote a script file to the disk
Sev: Low
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Compiled HTML File (T1218.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-compiled-html-help-file-wrote-a-script-file-to-the-disk

## Description

A compiled HTML help file wrote a script file to the disk. Compiled HTLM help files usually don't write script files to the disk. This behavior is often employed by malware that leverages malicious CHM files to deliver a 2nd stage payload.

## Attacker's goals

Deliver a 2nd stage payload or to avoid detection.

## Investigative actions

Check whether the initiator process is benign or normal for the host and/or user performing it. Check the file that was written to the disk for malicious activities.
