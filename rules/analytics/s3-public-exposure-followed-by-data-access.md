# S3 public exposure followed by data access

ID: analytics/s3-public-exposure-followed-by-data-access
Severity: Medium
Type: analytics
MITRE: Disable or Modify Tools (T1685), Data from Cloud Storage (T1530)
Tactics: Defense Impairment (TA0112), Collection (TA0009)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Public Exposure, Data Detection & Response

A cloud identity exposed an S3 bucket or object to public access and subsequently downloaded data from cloud storage. This sequence may indicate an adversary preparing for data exfiltration by first removing access controls.

## Goal

Expose cloud storage to public access and exfiltrate data from the cloud environment.

## Response

Check the identity which performed both the public exposure and the data download. Review whether the bucket exposure was intentional or unauthorized. Examine what data was downloaded and assess potential data loss.
