# Elevation to SYSTEM via services
Sev: Low
Tactic: Execution (TA0002); Privilege Escalation (TA0004)
Tech: Create or Modify System Process: Windows Service (T1543.003); System Services: Service Execution (T1569.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Malicious Service Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/elevation-to-system-via-services

## Description

Services were affected by a non SYSTEM integrity level process.

## Attacker's goals

Escalate privileges to system and execute commands.

## Investigative actions

Investigate the service being spawned on the host for malicious activities.

## Variations (fields that differ from the rule above)

### Elevation to SYSTEM via service creation

**Description:**
A service was created from a non SYSTEM integrity level process.

### Elevation to SYSTEM via service modification

**Description:**
An existing service was modified from a non SYSTEM integrity level process.
