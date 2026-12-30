# QLDB ledger permissions mode is not set to STANDARD misconfiguration detected in code

ID: appsec/appsec_aws_170
Severity: Medium
Tags: cortex-cloud, appsec

Amazon Quantum Ledger Database (Amazon QLDB) is a fully managed ledger database for cryptographically verifiable transaction logging. You can use the QLDB API or the AWS Command Line Interface (AWS CLI) to create, update, and delete ledgers in Amazon QLDB. You can also list all the ledgers in your account, or get information about a specific ledger.

## Response

Resource: AWS::QLDB::Ledger Arguments: Properties.PermissionsMode Resources: Default: Type: "AWS::QLDB::Ledger" Properties: ... +[source,go] PermissionsMode: "STANDARD"
