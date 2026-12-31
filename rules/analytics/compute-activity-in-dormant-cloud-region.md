# Compute activity in dormant cloud region
Sev: Low
Tactic: Stealth (TA0005)
Tech: Unused/Unsupported Cloud Regions (T1535)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: OCI Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/compute-activity-in-dormant-cloud-region

## Description

A compute resource was created or updated in a cloud region that has been dormant for this project.

## Attacker's goals

Create compute resources in unmonitored regions to evade detection for purposes such as hijacking resources or establishing persistence.

## Investigative actions

Verify if compute resources are authorized in this region. Terminate unauthorized compute resources and disable unused regions.

## Variations (fields that differ from the rule above)

### Compute activity in dormant cloud region from a non-VPN IP address
Sev: Informational

### A cloud compute instance was created in a dormant region
Sev: Medium

### Compute activity in dormant cloud region by a compromised AWS access key
Sev: High
