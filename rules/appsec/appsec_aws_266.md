# AWS RDS DB snapshot does not use Customer Managed Keys (CMKs) misconfiguration detected in code
RuleID: APPSEC_AWS_266
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-266

## Impact

This rule identifies database snapshots that were not encrypted with KMS. It is a best practice to manage your own encryption keys for all storage volumes and snapshots.

## How to Fix

Resource: aws_db_snapshot_copy Arguments: kms_key_id resource "aws_db_snapshot_copy" "pass" { source_db_snapshot_identifier = aws_db_snapshot.example.db_snapshot_arn target_db_snapshot_identifier = "testsnapshot1234-copy" }
