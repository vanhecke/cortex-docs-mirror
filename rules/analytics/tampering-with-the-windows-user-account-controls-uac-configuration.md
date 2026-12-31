# Tampering with the Windows User Account Controls (UAC) configuration
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism: Bypass User Account Control (T1548.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/tampering-with-the-windows-user-account-controls-uac-configuration

## Description

EnableLUA specifies whether Windows User Account Controls (UAC) notifies the user when programs try to modify the computer. UAC was formerly known as Limited User Account (LUA).

## Attacker's goals

Gain higher privileges by bypassing the User Account Control (UAC).

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Tampering with the Windows User Account Controls (UAC) configuration by a remote host
Sev: Medium

### Tampering with the Windows User Account Controls (UAC) configuration
Sev: Low

### Tampering with the Windows User Account Controls (UAC) configuration
Sev: Low
