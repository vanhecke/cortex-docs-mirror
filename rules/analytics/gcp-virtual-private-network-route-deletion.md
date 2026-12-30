# GCP Virtual Private Network Route Deletion

ID: analytics/gcp-virtual-private-network-route-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Network Denial of Service (T1498)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP VPC route was deleted. An attacker might use this technique to impact business workflows.

## Goal

Block the availability of targeted resources to users/services.

## Response

Check which services were affected by the route deletion. Check The cloud identity activity prior/after the route deletion.
