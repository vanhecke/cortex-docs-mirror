# Unusual use of a 'SysInternals' tool
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Obfuscated Files or Information (T1027)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-use-of-a-sysinternals-tool

## Description

An attacker may be trying to avoid detection by using an obfuscated copy of SysInternals tools.

## Attacker's goals

Attackers may leverage SysInternals tools for lateral movement, credential access, or to delete recovery backups to cause impact.

## Investigative actions

Check if the file is familiar to the user, if not, investigate further the source of it.

## Variations (fields that differ from the rule above)

### Unusual use of a 'SysInternals' tool by a process with an invalid or non-standard signature
Sev: High

### Unusual use of a 'SysInternals' tool that can be used for offensive operations
Sev: High

### A registry key related to SysInternals was modified by a known registry editor

**Description:**
A registry key related to SysInternals was modified by a known registry editor to circumvent a EULA prompt.
