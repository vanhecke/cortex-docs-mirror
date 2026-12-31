# GCP Virtual Private Cloud (VPC) Network Deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Network Denial of Service (T1498)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/gcp-virtual-private-cloud-vpc-network-deletion

## Description

A GCP VPC network was deleted. An attacker might use this technique to interrupt business resources and workflows.

## Attacker's goals

Block the availability of targeted resources to users/services.

## Investigative actions

Check which services were affected by the VPC deletion. Check the cloud identity activity before and after the VPC network deletion.
