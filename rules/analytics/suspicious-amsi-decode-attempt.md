# Suspicious AMSI decode attempt

ID: analytics/suspicious-amsi-decode-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Deobfuscate/Decode Files or Information (T1140)
Tactics: Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A script has executed commands that can be used to decode commands or files.

## Goal

Avoid security mitigations and detections.

## Response

Check the payload for malicious activity.
