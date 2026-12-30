# Compute activity in dormant cloud region

ID: analytics/compute-activity-in-dormant-cloud-region
Severity: Low
Type: analytics_bioc
MITRE: Unused/Unsupported Cloud Regions (T1535)
Tactics: Stealth (TA0005)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: OCI Analytics

A compute resource was created or updated in a cloud region that has been dormant for this project.

## Goal

Create compute resources in unmonitored regions to evade detection for purposes such as hijacking resources or establishing persistence.

## Response

Verify if compute resources are authorized in this region. Terminate unauthorized compute resources and disable unused regions.

## Variation 1: Compute activity in dormant cloud region from a non-VPN IP address

Name: Compute activity in dormant cloud region from a non-VPN IP address
Severity: Informational

## Variation 2: A cloud compute instance was created in a dormant region

Name: A cloud compute instance was created in a dormant region
Severity: Medium

## Variation 3: Compute activity in dormant cloud region by a compromised AWS access key

Name: Compute activity in dormant cloud region by a compromised AWS access key
Severity: High
