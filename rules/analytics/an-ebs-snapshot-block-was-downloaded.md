# An EBS snapshot block was downloaded

ID: analytics/an-ebs-snapshot-block-was-downloaded
Severity: Informational
Type: analytics_bioc
MITRE: Data from Cloud Storage (T1530), Automated Exfiltration (T1020)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response

An EBS snapshot block was downloaded using the EBS direct API. This may indicate an attacker's attempt to exfiltrate data from a volume snapshot in the cloud environment.

## Goal

Exfiltrate sensitive data from the cloud environment.

## Response

Check the accessed snapshot and corresponding volume. Monitor additional snapshot blocks downloads from the snapshot. Verify that the identity did not download any sensitive information that it shouldn't.

## Variation 1: An EBS snapshot block was downloaded from a snapshot with sensitive data

Name: An EBS snapshot block was downloaded from a snapshot with sensitive data
Severity: Medium
Description: An EBS snapshot block was downloaded using the EBS direct API. This may indicate an attacker's attempt to exfiltrate data from a volume snapshot in the cloud environment. The snapshot contains sensitive data.

## Variation 2: An unusual download of EBS snapshot block

Name: An unusual download of EBS snapshot block
Severity: Low
Description: An EBS snapshot block was downloaded using the EBS direct API. This may indicate an attacker's attempt to exfiltrate data from a volume snapshot in the cloud environment. The operation was not performed by this identity in the last 30 days.
