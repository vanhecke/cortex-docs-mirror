# A compiled HTML help file wrote a script file to the disk

ID: analytics/a-compiled-html-help-file-wrote-a-script-file-to-the-disk
Severity: Low
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Compiled HTML File (T1218.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A compiled HTML help file wrote a script file to the disk. Compiled HTLM help files usually don't write script files to the disk. This behavior is often employed by malware that leverages malicious CHM files to deliver a 2nd stage payload.

## Goal

Deliver a 2nd stage payload or to avoid detection.

## Response

Check whether the initiator process is benign or normal for the host and/or user performing it. Check the file that was written to the disk for malicious activities.
