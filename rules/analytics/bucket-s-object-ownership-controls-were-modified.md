# Bucket's object ownership controls were modified
Sev: Low
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/bucket-s-object-ownership-controls-were-modified

## Description

S3 bucket object ownership controls were modified.

## Attacker's goals

Maintain control and access to data that resides inside the S3 bucket.

## Investigative actions

Check if {cloud_best_identity_match} intended to modify bucket's object ownership. Check if the {aws_s3bucket_identifier} bucket contains any sensitive information.
