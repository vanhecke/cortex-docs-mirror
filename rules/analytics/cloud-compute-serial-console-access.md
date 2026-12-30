# Cloud compute serial console access

ID: analytics/cloud-compute-serial-console-access
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services: Direct Cloud VM Connections (T1021.008), Remote Services: Cloud Services (T1021.007)
Tactics: Lateral Movement (TA0008)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

An identity connected to a compute instance using serial console access. This may indicate an attacker attempting to move laterally between cloud instances.

## Goal

Utilize direct access to virtual infrastructure to pivot through a cloud environment.

## Response

Verify whether the identity should be making this action. Investigate which actions were performed via serial console access.

## Variation 1: Cloud compute serial console access by an identity with high administrative activity

Name: Cloud compute serial console access by an identity with high administrative activity
Description: An identity with high administrative activity connected to a compute instance using serial console access. This may indicate an attacker attempting to move laterally between cloud instances.

## Variation 2: Suspicious cloud compute serial console access in a project

Name: Suspicious cloud compute serial console access in a project
Severity: Low
