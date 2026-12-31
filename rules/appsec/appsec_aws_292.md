# DocDB Global Cluster is not encrypted at rest misconfiguration detected in code
RuleID: APPSEC_AWS_292
Sev: HIGH
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-292

## Impact

This rule is checking to see if a DocDB Global Cluster is encrypted at rest. The default setting for this is unencrypted. Data encryption at rest is critical for securing sensitive data and protecting it from unauthorized access. If data is not encrypted, it could potentially be exposed to cybercriminals, which could lead to data breaches and other significant security incidents. Therefore, failing to encrypt sensitive data at rest is a significant security risk.

## How to Fix

Resource: aws_docdb_global_cluster Arguments: storage_encrypted To fix this issue, you should enable encryption at rest for your DocDB Global Cluster. This can be done by setting the storage_encrypted parameter to true in your Terraform configuration file. The above code is secure because setting storage_encrypted = true encrypts all data at rest for the DocDB Global Cluster instance. This protects your data by preventing unauthorized access and maintaining its confidentiality even when the storage is compromised. AWS takes care of the encryption and decryption process transparently with minimal impact on performance. resource "aws_docdb_global_cluster" "example" { global_cluster_identifier = "example" storage_encrypted = true }
