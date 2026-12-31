# A user connected a new USB storage device to multiple hosts
Sev: Low
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data Staged (T1074); Exfiltration Over Physical Medium: Exfiltration over USB (T1052.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/a-user-connected-a-new-usb-storage-device-to-multiple-hosts

## Description

A user connected a new USB storage device to multiple endpoints.

## Attacker's goals

The attacker may use a USB storage device connection for data exfiltration or data collection.

## Investigative actions

Investigate the USB storage device related process and file events to determine if it was used for legitimate purposes or malicious activity.
