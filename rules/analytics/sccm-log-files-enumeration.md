# SCCM log files enumeration
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Log Enumeration (T1654)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Microsoft SCCM Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sccm-log-files-enumeration

## Description

Multiple local SCCM logs were accessed within a short period of time.

## Attacker's goals

Enumerate data about the SCCM configuration, infrastructure and deployments.

## Investigative actions

Check suspicious network connections from the process or host. Check if the user account that initiated the enumeration is supposed to access these files.

## Variations (fields that differ from the rule above)

### Suspicious SCCM log files enumeration
Sev: Low

**Description:**
Multiple local SCCM logs were abnormally accessed within a short period of time.
