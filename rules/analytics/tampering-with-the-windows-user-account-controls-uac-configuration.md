# Tampering with the Windows User Account Controls (UAC) configuration

ID: analytics/tampering-with-the-windows-user-account-controls-uac-configuration
Severity: Informational
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism: Bypass User Account Control (T1548.002)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

EnableLUA specifies whether Windows User Account Controls (UAC) notifies the user when programs try to modify the computer. UAC was formerly known as Limited User Account (LUA).

## Goal

Gain higher privileges by bypassing the User Account Control (UAC).

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Tampering with the Windows User Account Controls (UAC) configuration by a remote host

Name: Tampering with the Windows User Account Controls (UAC) configuration by a remote host
Severity: Medium

## Variation 2: Tampering with the Windows User Account Controls (UAC) configuration

Severity: Low

## Variation 3: Tampering with the Windows User Account Controls (UAC) configuration

Severity: Low
