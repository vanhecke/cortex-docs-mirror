# Redshift clusters version upgrade is not default misconfiguration detected in code
RuleID: APPSEC_AWS_141
Sev: LOW
Cat: Storage
Subcat: Versioning
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-141

## Impact

With Allow Version Upgrade feature enabled, the Amazon Redshift engine upgrades (also known as major version upgrades) will occur automatically so the data warehouse service engine can get the newest features, bug fixes or the latest security patches released.

## How to Fix

Resource: aws_redshift_cluster Arguments: allow_version_upgrade resource "aws_redshift_cluster" "default" { ... + allow_version_upgrade = true }
