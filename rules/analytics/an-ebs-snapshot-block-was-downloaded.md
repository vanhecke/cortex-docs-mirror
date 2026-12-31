# An EBS snapshot block was downloaded
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data from Cloud Storage (T1530); Automated Exfiltration (T1020)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-ebs-snapshot-block-was-downloaded

## Description

An EBS snapshot block was downloaded using the EBS direct API. This may indicate an attacker's attempt to exfiltrate data from a volume snapshot in the cloud environment.

## Attacker's goals

Exfiltrate sensitive data from the cloud environment.

## Investigative actions

Check the accessed snapshot and corresponding volume. Monitor additional snapshot blocks downloads from the snapshot. Verify that the identity did not download any sensitive information that it shouldn't.

## Variations (fields that differ from the rule above)

### An EBS snapshot block was downloaded from a snapshot with sensitive data
Sev: Medium

**Description:**
An EBS snapshot block was downloaded using the EBS direct API. This may indicate an attacker's attempt to exfiltrate data from a volume snapshot in the cloud environment. The snapshot contains sensitive data.

### An unusual download of EBS snapshot block
Sev: Low

**Description:**
An EBS snapshot block was downloaded using the EBS direct API. This may indicate an attacker's attempt to exfiltrate data from a volume snapshot in the cloud environment. The operation was not performed by this identity in the last 30 days.
