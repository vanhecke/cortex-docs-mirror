# A user connected a USB storage device for the first time
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data Staged (T1074); Exfiltration Over Physical Medium: Exfiltration over USB (T1052.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-connected-a-usb-storage-device-for-the-first-time

## Description

A user connected a USB storage device for the first time in the past 30 days.

## Attacker's goals

The attacker may use a USB storage device connection for data exfiltration or data collection.

## Investigative actions

Investigate the USB storage device related process and file events to determine if it was used for legitimate purposes or malicious activity.
