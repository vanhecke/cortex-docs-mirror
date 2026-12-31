# Multiple cloud snapshots export
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response
ActP: 14 Days
TestP: 2 Hours
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/multiple-cloud-snapshots-export

## Description

A cloud identity has downloaded multiple virtual machines or DB snapshots locally.

## Attacker's goals

Exfiltrate sensitive data that resides on the disk.

## Investigative actions

Check if the identity intended to export the virtual machines or DB snapshots. Check if the identity performed additional operations in the cloud environment that might be malicious.

## Variations (fields that differ from the rule above)

### Multiple cloud snapshots export
Sev: High

**Description:**
A cloud identity has downloaded multiple virtual machines or DB snapshots from an external IP address. This action was unusual based on the cloud project history.

### Multiple cloud snapshots export
Sev: Medium

**Description:**
A cloud identity has downloaded multiple virtual machines or DB snapshots from an external IP address. This action was unusual based on The cloud identity history.

### Multiple cloud snapshots export
Sev: Low

**Description:**
A cloud identity has downloaded multiple virtual machines or DB snapshots locally. This action was unusual based on the unsuccessful attempts rate.

### Multiple cloud snapshots export
Sev: Low

**Description:**
A cloud identity has downloaded multiple virtual machines or DB snapshots locally. This action was unusual based on the cloud project or identity history.
