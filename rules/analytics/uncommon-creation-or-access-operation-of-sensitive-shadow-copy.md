# Uncommon creation or access operation of sensitive shadow copy

ID: analytics/uncommon-creation-or-access-operation-of-sensitive-shadow-copy
Severity: Low
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An uncommon creation or access of a sensitive Shadow Copy volume path.

## Goal

Attackers may try to copy sensitive data or dump OS credentials from the host file system by using Shadow Copy volume utilities.

## Response

Verify if the shadow copy operation is part of an IT activity. Look for other hosts performing the same shadow copy event with similar causality process behavior.* Inspect the causality process and its characteristics as they appear on other hosts.

## Variation 1: Uncommon creation or access operation of sensitive shadow copy by a remote actor

Name: Uncommon creation or access operation of sensitive shadow copy by a remote actor
Response: Verify if the shadow copy operation is part of an IT activity. Look for other hosts performing the same shadow copy event with similar causality process behavior.* Inspect the causality process and its characteristics as they appear on other hosts. Investigate the remote machine, search for the stolen shadow copies and for any infection that may initiated the activity.

## Variation 2: Uncommon creation or access operation of sensitive shadow copy by a high-risk process

Name: Uncommon creation or access operation of sensitive shadow copy by a high-risk process
Severity: High
Description: An uncommon creation or access of a sensitive Shadow Copy volume path by a high-risk process.
