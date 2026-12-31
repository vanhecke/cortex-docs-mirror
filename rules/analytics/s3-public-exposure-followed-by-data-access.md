# S3 public exposure followed by data access
Sev: Medium
Tactic: Defense Impairment (TA0112); Collection (TA0009)
Tech: Disable or Modify Tools (T1685); Data from Cloud Storage (T1530)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Public Exposure, Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/s3-public-exposure-followed-by-data-access

## Description

A cloud identity exposed an S3 bucket or object to public access and subsequently downloaded data from cloud storage. This sequence may indicate an adversary preparing for data exfiltration by first removing access controls.

## Attacker's goals

Expose cloud storage to public access and exfiltrate data from the cloud environment.

## Investigative actions

Check the identity which performed both the public exposure and the data download. Review whether the bucket exposure was intentional or unauthorized. Examine what data was downloaded and assess potential data loss.
