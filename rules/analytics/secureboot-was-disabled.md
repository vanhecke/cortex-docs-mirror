# SecureBoot was disabled
Sev: Low
Tactic: Persistence (TA0003)
Tech: Pre-OS Boot (T1542)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 14 Days
src: analytics-alerts/alerts-by-name/secureboot-was-disabled

## Description

SecureBoot was disabled, this might be indicative of someone trying to install an alternate non-UEFI supported OS.

## Attacker's goals

Disable SecureBoot to install another OS on the machine.

## Investigative actions

Check if a new operating system was installed on the same hardware.
