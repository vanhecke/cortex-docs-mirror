# S3 configuration deletion

ID: analytics/s3-configuration-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Data Encrypted for Impact (T1486)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Stealth Tactics, Cloud Data Asset Configuration, Data Detection & Response

An S3 bucket configuration has been deleted. This may affect the S3 access, and the objects it contains.

## Goal

Modify the S3 configuration and expose stored sensitive data.

## Response

Check what data is stored on the S3. Check which configuration change has been made. Verify this change did not make this S3 publicly available.
