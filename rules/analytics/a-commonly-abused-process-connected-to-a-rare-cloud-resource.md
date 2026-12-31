# A commonly abused process connected to a rare cloud resource
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol: Web Protocols (T1071.001)
ReqData: XDR Agent
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-commonly-abused-process-connected-to-a-rare-cloud-resource

## Description

A commonly abused process connected to a rare cloud resource.

## Attacker's goals

Communicate with the attacker's Command and Control (C2) infrastructure.

## Investigative actions

Investigate the actor process connected to the cloud resource. Is this use case usually takes place within the org? Determine if the cloud resource is owned by your organization or a known external entity. Assess whether this communication pattern is expected or not.

## Variations (fields that differ from the rule above)

### A commonly abused software develop tool connected to a rare cloud resource
Sev: Informational

**Description:**
A commonly abused software develop tool connected to a rare cloud resource.

### A commonly abused rare process connected to a rare cloud resource

**Description:**
A commonly abused rare process connected to a rare cloud resource.

### A commonly abused renamed process connected to a rare cloud resource
Sev: Medium
Tactic: Command and Control (TA0011); Stealth (TA0005)
Tech: Application Layer Protocol: Web Protocols (T1071.001); Masquerading (T1036)

**Description:**
A commonly abused renamed process connected to a rare cloud resource.
