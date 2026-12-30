# Elevation to SYSTEM via services

ID: analytics/elevation-to-system-via-services
Severity: Low
Type: analytics_bioc
MITRE: Create or Modify System Process: Windows Service (T1543.003), System Services: Service Execution (T1569.002)
Tactics: Execution (TA0002), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Malicious Service Analytics

Services were affected by a non SYSTEM integrity level process.

## Goal

Escalate privileges to system and execute commands.

## Response

Investigate the service being spawned on the host for malicious activities.

## Variation 1: Elevation to SYSTEM via service creation

Name: Elevation to SYSTEM via service creation
Description: A service was created from a non SYSTEM integrity level process.

## Variation 2: Elevation to SYSTEM via service modification

Name: Elevation to SYSTEM via service modification
Description: An existing service was modified from a non SYSTEM integrity level process.
