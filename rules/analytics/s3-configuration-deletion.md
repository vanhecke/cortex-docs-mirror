# S3 configuration deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Encrypted for Impact (T1486)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Stealth Tactics, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/s3-configuration-deletion

## Description

An S3 bucket configuration has been deleted. This may affect the S3 access, and the objects it contains.

## Attacker's goals

Modify the S3 configuration and expose stored sensitive data.

## Investigative actions

Check what data is stored on the S3. Check which configuration change has been made. Verify this change did not make this S3 publicly available.
