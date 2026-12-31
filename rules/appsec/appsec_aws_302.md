# AWS RDS snapshots are accessible to public misconfiguration detected in code
RuleID: APPSEC_AWS_302
Sev: MEDIUM
Cat: Public Exposure
Subcat: Storage Buckets
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: a707de6a-11b7-478a-b636-5e21ee1f6162
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-302

## Impact

This rule is checking to ensure that database snapshots are not publicly accessible. Database snapshots are backups of your database that allow you to restore data from a particular point in time. Making these snapshots public can expose sensitive information, compromising the integrity and security of the data stored in your database. Therefore, it's crucial to keep these snapshots private to prevent unauthorized access and the potential misuse of your data.

## How to Fix

Resource: aws_db_snapshot Arguments: shared_accounts To fix this issue, you need to ensure that shared_accounts is not set to all. resource "aws_db_snapshot" "fail" { db_instance_identifier = aws_db_instance.bar.id db_snapshot_identifier = "testsnapshot1234" - shared_accounts=["all"] }
