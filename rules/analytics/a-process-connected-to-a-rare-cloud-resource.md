# A process connected to a rare cloud resource
Sev: Informational
Tactic: Command and Control (TA0011); Exfiltration (TA0010)
Tech: Application Layer Protocol: Web Protocols (T1071.001); Exfiltration Over Web Service: Exfiltration to Cloud Storage (T1567.002)
ReqData: XDR Agent
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-process-connected-to-a-rare-cloud-resource

## Description

A process connected to a rare cloud resource.

## Attacker's goals

Communicate with the attacker's Command and Control (C2) infrastructure.

## Investigative actions

Investigate the actor process connected to the cloud resource. Determine if the cloud resource is owned by your organization or a known external entity. Assess whether this communication pattern is expected or not.

## Variations (fields that differ from the rule above)

### A browser process connected to a rare cloud resource

**Description:**
A browser process connected to a rare cloud resource.

### A process connected to an atypical rare cloud resource

**Description:**
A process connected to an atypical rare cloud resource.

### A process connected to a rare cloud resource atypical to this agent

**Description:**
A process connected to a rare cloud resource atypical to this agent.
