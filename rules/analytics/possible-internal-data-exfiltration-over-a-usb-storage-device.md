# Possible internal data exfiltration over a USB storage device
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Exfiltration Over Physical Medium: Exfiltration over USB (T1052.001); Data Staged: Local Data Staging (T1074.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-internal-data-exfiltration-over-a-usb-storage-device

## Description

A user generated abnormal massive file activity to a connected USB storage device.

## Attacker's goals

Collect data and stage it on an endpoint in the organization.

## Investigative actions

Check whether the process that created the massive file activity creates network connections as well. Check whether the USB storage device is new to the organization. Check whether other users in the organization used the same process for massive file activity.

## Variations (fields that differ from the rule above)

### Possible internal data exfiltration of over 500 MB via USB storage device
Sev: Low
