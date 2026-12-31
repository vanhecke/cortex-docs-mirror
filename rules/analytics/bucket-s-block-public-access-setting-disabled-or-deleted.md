# Bucket's block public access setting disabled or deleted
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/bucket-s-block-public-access-setting-disabled-or-deleted

## Description

S3 bucket block public access setting turned off or deleted.

## Attacker's goals

Expose bucket to the public and maintain access to bucket's resources avoiding detection.

## Investigative actions

Check if {cloud_best_identity_match} intended to modify block public access settings. Check if the {bucket_name} bucket contains any sensitive information.
