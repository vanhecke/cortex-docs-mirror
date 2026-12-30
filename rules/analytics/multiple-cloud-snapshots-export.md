# Multiple cloud snapshots export

ID: analytics/multiple-cloud-snapshots-export
Severity: Informational
Type: analytics
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response

A cloud identity has downloaded multiple virtual machines or DB snapshots locally.

## Goal

Exfiltrate sensitive data that resides on the disk.

## Response

Check if the identity intended to export the virtual machines or DB snapshots. Check if the identity performed additional operations in the cloud environment that might be malicious.

## Variation 1: Multiple cloud snapshots export

Severity: High
Description: A cloud identity has downloaded multiple virtual machines or DB snapshots from an external IP address. This action was unusual based on the cloud project history.

## Variation 2: Multiple cloud snapshots export

Severity: Medium
Description: A cloud identity has downloaded multiple virtual machines or DB snapshots from an external IP address. This action was unusual based on The cloud identity history.

## Variation 3: Multiple cloud snapshots export

Severity: Low
Description: A cloud identity has downloaded multiple virtual machines or DB snapshots locally. This action was unusual based on the unsuccessful attempts rate.

## Variation 4: Multiple cloud snapshots export

Severity: Low
Description: A cloud identity has downloaded multiple virtual machines or DB snapshots locally. This action was unusual based on the cloud project or identity history.
