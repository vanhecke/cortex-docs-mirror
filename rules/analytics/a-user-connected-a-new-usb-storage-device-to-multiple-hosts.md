# A user connected a new USB storage device to multiple hosts

ID: analytics/a-user-connected-a-new-usb-storage-device-to-multiple-hosts
Severity: Low
Type: analytics
MITRE: Data Staged (T1074), Exfiltration Over Physical Medium: Exfiltration over USB (T1052.001)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

A user connected a new USB storage device to multiple endpoints.

## Goal

The attacker may use a USB storage device connection for data exfiltration or data collection.

## Response

Investigate the USB storage device related process and file events to determine if it was used for legitimate purposes or malicious activity.
