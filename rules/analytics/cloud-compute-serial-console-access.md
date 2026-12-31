# Cloud compute serial console access
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Direct Cloud VM Connections (T1021.008); Remote Services: Cloud Services (T1021.007)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-compute-serial-console-access

## Description

An identity connected to a compute instance using serial console access. This may indicate an attacker attempting to move laterally between cloud instances.

## Attacker's goals

Utilize direct access to virtual infrastructure to pivot through a cloud environment.

## Investigative actions

Verify whether the identity should be making this action. Investigate which actions were performed via serial console access.

## Variations (fields that differ from the rule above)

### Cloud compute serial console access by an identity with high administrative activity

**Description:**
An identity with high administrative activity connected to a compute instance using serial console access. This may indicate an attacker attempting to move laterally between cloud instances.

### Suspicious cloud compute serial console access in a project
Sev: Low
