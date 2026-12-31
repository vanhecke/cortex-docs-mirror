# Azure route table creation or modification
Sev: Informational
Tactic: Lateral Movement (TA0008); Defense Impairment (TA0112)
Tech: Modify Cloud Compute Infrastructure (T1578); Network Boundary Bridging (T1599); Remote Services: Cloud Services (T1021.007)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-route-table-creation-or-modification

## Description

An Azure route table, or one of its individual routes, was created or modified. Azure route tables control how traffic flows between subnets and virtual networks. Adversaries can tamper with route tables to redirect traffic to attacker-controlled destinations, bypassing security appliances or enabling man-in-the-middle attacks.

## Attacker's goals

Redirect or intercept network traffic, bypass security appliances (firewalls, NVAs), or enable lateral movement between Azure subnets.

## Investigative actions

Verify whether the identity should be making route table changes. Inspect the route's address prefix and next-hop -- a 0.0.0.0/0 route pointing at a Virtual Appliance or an internal IP is a strong tamper indicator. Examine other API calls made by the identity around the same time.

## Variations (fields that differ from the rule above)

### Unusual Azure route table creation or modification
Sev: Low
