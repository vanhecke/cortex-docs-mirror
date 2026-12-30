# A user connected a USB storage device for the first time

ID: analytics/a-user-connected-a-usb-storage-device-for-the-first-time
Severity: Informational
Type: analytics_bioc
MITRE: Data Staged (T1074), Exfiltration Over Physical Medium: Exfiltration over USB (T1052.001)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

A user connected a USB storage device for the first time in the past 30 days.

## Goal

The attacker may use a USB storage device connection for data exfiltration or data collection.

## Response

Investigate the USB storage device related process and file events to determine if it was used for legitimate purposes or malicious activity.
