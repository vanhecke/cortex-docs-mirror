# SecureBoot was disabled

ID: analytics/secureboot-was-disabled
Severity: Low
Type: analytics_bioc
MITRE: Pre-OS Boot (T1542)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

SecureBoot was disabled, this might be indicative of someone trying to install an alternate non-UEFI supported OS.

## Goal

Disable SecureBoot to install another OS on the machine.

## Response

Check if a new operating system was installed on the same hardware.
