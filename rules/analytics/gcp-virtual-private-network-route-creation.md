# GCP Virtual Private Network Route Creation

ID: analytics/gcp-virtual-private-network-route-creation
Severity: Informational
Type: analytics_bioc
MITRE: Network Denial of Service (T1498)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP VPC route was created. An attacker might use this technique to impact business workflows.

## Goal

Block the availability of targeted resources to users/services.

## Response

Check which services were affected by the route creation. Check the cloud identity activity before or after the route creation.
