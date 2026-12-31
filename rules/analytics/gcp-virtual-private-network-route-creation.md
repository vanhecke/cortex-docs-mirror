# GCP Virtual Private Network Route Creation
Sev: Informational
Tactic: Impact (TA0040)
Tech: Network Denial of Service (T1498)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/gcp-virtual-private-network-route-creation

## Description

A GCP VPC route was created. An attacker might use this technique to impact business workflows.

## Attacker's goals

Block the availability of targeted resources to users/services.

## Investigative actions

Check which services were affected by the route creation. Check the cloud identity activity before or after the route creation.
