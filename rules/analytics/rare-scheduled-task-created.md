# Rare scheduled task created

ID: analytics/rare-scheduled-task-created
Severity: Informational
Type: analytics_bioc
MITRE: Scheduled Task/Job (T1053)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Impacket Analytics, Scheduled tasks Analytics

A new rare scheduled task was created with a rare path and a rare command line.

## Goal

Attackers may attempt to gain persistence on the endpoint using scheduled task.

## Response

Review the action of the created scheduled task. Investigate the execution chain of the process creating the scheduled task.

## Variation 1: Rare scheduled task created by an injected actor

Name: Rare scheduled task created by an injected actor
Severity: High
Description: A new rare scheduled task was created by an injected actor with a rare path and a rare command line.

## Variation 2: Uncommon remote scheduled task created

Name: Uncommon remote scheduled task created
Severity: Medium
Description: A new uncommon remote scheduled task was created with a rare path and a rare command line.
Goal: Attackers may attempt to gain persistence or perform lateral movement to new hosts to expand the foothold within a network.
Response: Review the action of the created scheduled task. Correlate the RPC call from the source host and understand which software initiated it.
MITRE: Scheduled Task/Job (T1053), Remote Services (T1021)
Tactics: Persistence (TA0003), Lateral Movement (TA0008)

## Variation 3: Rare masquerading scheduled task created

Name: Rare masquerading scheduled task created
Severity: Low
Description: A new rare masquerading scheduled task was created with a rare masquerading path and a rare masquerading command line.
Goal: Attackers may attempt to gain persistence or perform lateral movement to new hosts to expand the foothold within a network.
Response: Review the action of the created scheduled task. Correlate the RPC call from the source host and understand which software initiated it.
MITRE: Scheduled Task/Job (T1053), Remote Services (T1021)
Tactics: Persistence (TA0003), Lateral Movement (TA0008)

## Variation 4: Uncommon local scheduled task created

Name: Uncommon local scheduled task created
Severity: Low
Description: A new uncommon local scheduled task was created with a rare path and a rare command line.

## Variation 5: Highly rare scheduled task created

Name: Highly rare scheduled task created
Severity: Low
Description: A new highly rare scheduled task was created with a rare path and a rare command line.
