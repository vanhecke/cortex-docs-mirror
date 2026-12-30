# Unusual use of a 'SysInternals' tool

ID: analytics/unusual-use-of-a-sysinternals-tool
Severity: Informational
Type: analytics_bioc
MITRE: Obfuscated Files or Information (T1027)
Tactics: Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An attacker may be trying to avoid detection by using an obfuscated copy of SysInternals tools.

## Goal

Attackers may leverage SysInternals tools for lateral movement, credential access, or to delete recovery backups to cause impact.

## Response

Check if the file is familiar to the user, if not, investigate further the source of it.

## Variation 1: Unusual use of a 'SysInternals' tool by a process with an invalid or non-standard signature

Name: Unusual use of a 'SysInternals' tool by a process with an invalid or non-standard signature
Severity: High

## Variation 2: Unusual use of a 'SysInternals' tool that can be used for offensive operations

Name: Unusual use of a 'SysInternals' tool that can be used for offensive operations
Severity: High

## Variation 3: A registry key related to SysInternals was modified by a known registry editor

Name: A registry key related to SysInternals was modified by a known registry editor
Description: A registry key related to SysInternals was modified by a known registry editor to circumvent a EULA prompt.
