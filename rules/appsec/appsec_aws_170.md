# QLDB ledger permissions mode is not set to STANDARD misconfiguration detected in code
RuleID: APPSEC_AWS_170
Sev: MEDIUM
Cat: Storage
Subcat: Permissions
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-170

## Impact

Amazon Quantum Ledger Database (Amazon QLDB) is a fully managed ledger database for cryptographically verifiable transaction logging. You can use the QLDB API or the AWS Command Line Interface (AWS CLI) to create, update, and delete ledgers in Amazon QLDB. You can also list all the ledgers in your account, or get information about a specific ledger.

## How to Fix

Resource: AWS::QLDB::Ledger Arguments: Properties.PermissionsMode Resources: Default: Type: "AWS::QLDB::Ledger" Properties: ... +[source,go] PermissionsMode: "STANDARD"
