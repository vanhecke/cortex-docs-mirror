# Possible data exfiltration over a USB storage device

ID: analytics/possible-data-exfiltration-over-a-usb-storage-device
Severity: Informational
Type: analytics
MITRE: Exfiltration Over Physical Medium: Exfiltration over USB (T1052.001), Data Staged: Local Data Staging (T1074.001)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

A process generated massive file creation, renaming and write activity to a USB storage device.

## Goal

Collect data and stage it on an endpoint in the organization.

## Response

Check whether the process that created the massive file activity creates network connections as well. Check whether the USB storage device is new to the organization. Check whether other users in the organization used the same process for massive file activity.
