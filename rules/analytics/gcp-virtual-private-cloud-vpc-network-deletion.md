# GCP Virtual Private Cloud (VPC) Network Deletion

ID: analytics/gcp-virtual-private-cloud-vpc-network-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Network Denial of Service (T1498)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP VPC network was deleted. An attacker might use this technique to interrupt business resources and workflows.

## Goal

Block the availability of targeted resources to users/services.

## Response

Check which services were affected by the VPC deletion. Check the cloud identity activity before and after the VPC network deletion.
