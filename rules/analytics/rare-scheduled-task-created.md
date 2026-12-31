# Rare scheduled task created
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Scheduled Task/Job (T1053)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Impacket Analytics, Scheduled tasks Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-scheduled-task-created

## Description

A new rare scheduled task was created with a rare path and a rare command line.

## Attacker's goals

Attackers may attempt to gain persistence on the endpoint using scheduled task.

## Investigative actions

Review the action of the created scheduled task. Investigate the execution chain of the process creating the scheduled task.

## Variations (fields that differ from the rule above)

### Rare scheduled task created by an injected actor
Sev: High

**Description:**
A new rare scheduled task was created by an injected actor with a rare path and a rare command line.

### Uncommon remote scheduled task created
Sev: Medium
Tactic: Persistence (TA0003); Lateral Movement (TA0008)
Tech: Scheduled Task/Job (T1053); Remote Services (T1021)

**Description:**
A new uncommon remote scheduled task was created with a rare path and a rare command line.

**Attacker's goals:**
Attackers may attempt to gain persistence or perform lateral movement to new hosts to expand the foothold within a network.

**Investigative actions:**
Review the action of the created scheduled task. Correlate the RPC call from the source host and understand which software initiated it.

### Rare masquerading scheduled task created
Sev: Low
Tactic: Persistence (TA0003); Lateral Movement (TA0008)
Tech: Scheduled Task/Job (T1053); Remote Services (T1021)

**Description:**
A new rare masquerading scheduled task was created with a rare masquerading path and a rare masquerading command line.

**Attacker's goals:**
Attackers may attempt to gain persistence or perform lateral movement to new hosts to expand the foothold within a network.

**Investigative actions:**
Review the action of the created scheduled task. Correlate the RPC call from the source host and understand which software initiated it.

### Uncommon local scheduled task created
Sev: Low

**Description:**
A new uncommon local scheduled task was created with a rare path and a rare command line.

### Highly rare scheduled task created
Sev: Low

**Description:**
A new highly rare scheduled task was created with a rare path and a rare command line.
