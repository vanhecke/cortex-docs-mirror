# AWS replicated backups are not encrypted at rest by Key Management Service (KMS) using a Customer Ma
RuleID: APPSEC_AWS_245
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-245

## Impact

Ensure replicated backups are encrypted at rest using KMS CMKs
