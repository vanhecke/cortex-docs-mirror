# Uncommon creation or access operation of sensitive shadow copy
Sev: Low
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-creation-or-access-operation-of-sensitive-shadow-copy

## Description

An uncommon creation or access of a sensitive Shadow Copy volume path.

## Attacker's goals

Attackers may try to copy sensitive data or dump OS credentials from the host file system by using Shadow Copy volume utilities.

## Investigative actions

Verify if the shadow copy operation is part of an IT activity. Look for other hosts performing the same shadow copy event with similar causality process behavior.* Inspect the causality process and its characteristics as they appear on other hosts.

## Variations (fields that differ from the rule above)

### Uncommon creation or access operation of sensitive shadow copy by a remote actor

**Investigative actions:**
Verify if the shadow copy operation is part of an IT activity. Look for other hosts performing the same shadow copy event with similar causality process behavior.* Inspect the causality process and its characteristics as they appear on other hosts. Investigate the remote machine, search for the stolen shadow copies and for any infection that may initiated the activity.

### Uncommon creation or access operation of sensitive shadow copy by a high-risk process
Sev: High

**Description:**
An uncommon creation or access of a sensitive Shadow Copy volume path by a high-risk process.
