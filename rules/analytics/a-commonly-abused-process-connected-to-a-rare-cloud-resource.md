# A commonly abused process connected to a rare cloud resource

ID: analytics/a-commonly-abused-process-connected-to-a-rare-cloud-resource
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol: Web Protocols (T1071.001)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: EDR Windows C2 Analytics

A commonly abused process connected to a rare cloud resource.

## Goal

Communicate with the attacker's Command and Control (C2) infrastructure.

## Response

Investigate the actor process connected to the cloud resource. Is this use case usually takes place within the org? Determine if the cloud resource is owned by your organization or a known external entity. Assess whether this communication pattern is expected or not.

## Variation 1: A commonly abused software develop tool connected to a rare cloud resource

Name: A commonly abused software develop tool connected to a rare cloud resource
Severity: Informational
Description: A commonly abused software develop tool connected to a rare cloud resource.

## Variation 2: A commonly abused rare process connected to a rare cloud resource

Name: A commonly abused rare process connected to a rare cloud resource
Description: A commonly abused rare process connected to a rare cloud resource.

## Variation 3: A commonly abused renamed process connected to a rare cloud resource

Name: A commonly abused renamed process connected to a rare cloud resource
Severity: Medium
Description: A commonly abused renamed process connected to a rare cloud resource.
MITRE: Application Layer Protocol: Web Protocols (T1071.001), Masquerading (T1036)
Tactics: Command and Control (TA0011), Stealth (TA0005)
