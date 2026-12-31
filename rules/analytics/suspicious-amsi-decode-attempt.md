# Suspicious AMSI decode attempt
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Deobfuscate/Decode Files or Information (T1140)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Minute
src: analytics-alerts/alerts-by-name/suspicious-amsi-decode-attempt

## Description

A script has executed commands that can be used to decode commands or files.

## Attacker's goals

Avoid security mitigations and detections.

## Investigative actions

Check the payload for malicious activity.
