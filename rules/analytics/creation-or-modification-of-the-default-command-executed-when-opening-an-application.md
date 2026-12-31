# Creation or modification of the default command executed when opening an application
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism: Bypass User Account Control (T1548.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/creation-or-modification-of-the-default-command-executed-when-opening-an-application

## Description

Creation or modification of these registry keys can cause the execution of the specified programs, bypassing UAC.

## Attacker's goals

Gain higher privileges by bypassing the User Account Control (UAC).

## Investigative actions

Check the registry data modified for a potentially malicious command line. Look for processes running matching the command line for malicious activity.

## Variations (fields that differ from the rule above)

### Creation or modification of the default command executed when opening the Microsoft optional features settings (Fodhelper.exe)
Sev: Medium

### Creation or modification of the default command executed when opening an MMC application
Sev: Medium

### Creation or modification of the default command executed when opening Windows backup and restore (sdclt.exe)
Sev: Medium

### Creation or modification of the default command executed when opening Windows Store settings (Wsreset.exe)
Sev: Medium
