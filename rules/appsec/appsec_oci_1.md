# OCI private keys are hard coded in the provider misconfiguration detected in code
RuleID: APPSEC_OCI_1
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-oci-1

## Impact

When accessing OCI programmatically, users can use a password protected certificate. Including that password in your files that are checked into a repository leaves you exposed to account hijacking. We recommend using a secrets store or security tokens for secure access.

## How to Fix

provider "oci" { - private_key_password = "secretPassword" }
