# Creation or modification of the default command executed when opening an application

ID: analytics/creation-or-modification-of-the-default-command-executed-when-opening-an-application
Severity: Informational
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism: Bypass User Account Control (T1548.002)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Creation or modification of these registry keys can cause the execution of the specified programs, bypassing UAC.

## Goal

Gain higher privileges by bypassing the User Account Control (UAC).

## Response

Check the registry data modified for a potentially malicious command line. Look for processes running matching the command line for malicious activity.

## Variation 1: Creation or modification of the default command executed when opening the Microsoft optional features settings (Fodhelper.exe)

Name: Creation or modification of the default command executed when opening the Microsoft optional features settings (Fodhelper.exe)
Severity: Medium

## Variation 2: Creation or modification of the default command executed when opening an MMC application

Name: Creation or modification of the default command executed when opening an MMC application
Severity: Medium

## Variation 3: Creation or modification of the default command executed when opening Windows backup and restore (sdclt.exe)

Name: Creation or modification of the default command executed when opening Windows backup and restore (sdclt.exe)
Severity: Medium

## Variation 4: Creation or modification of the default command executed when opening Windows Store settings (Wsreset.exe)

Name: Creation or modification of the default command executed when opening Windows Store settings (Wsreset.exe)
Severity: Medium
