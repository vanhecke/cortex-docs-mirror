# DocDB does not have audit logs enabled misconfiguration detected in code
RuleID: APPSEC_AWS_104
Sev: LOW
Cat: Storage
Subcat: Alerting
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-104

## Impact

Enabling audit logs for Amazon DocumentDB (DocDB) can help you to monitor and track activity within your DocDB cluster. Audit logs provide a record of database activity, including details about the activity itself (e.g., which database was accessed, what type of operation was performed), as well as information about the user or application that initiated the activity.

## How to Fix

Resource: AWS::DocDB::DBClusterParameterGroup Arguments: Parameters.audit_logs Resources: DocDBParameterGroupEnabled: Type: "AWS::DocDB::DBClusterParameterGroup" Properties: ... + Parameters: + audit_logs: "enabled" ...
