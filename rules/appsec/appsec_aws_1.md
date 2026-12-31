# AWS IAM policies that allow full administrative privileges are created misconfiguration detected in
RuleID: APPSEC_AWS_1
Sev: LOW
Cat: IAM
Subcat: Overly Permissive
FW: Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-1

## Impact

IAM policies are the means by which privileges are granted to users, groups, and roles. Standard security practice is to grant least privilege this is granting only the permissions required to perform a task. Providing full administrative may expose resources to potentially unwanted actions. We recommend: You determine what users need to do, then craft policies allowing them to perform only those tasks. You do not allow all users full administrative privileges. You start with a minimum set of permissions and grant additional permissions as necessary. IAM policies that have a statement with Effect: Allow with Action: * over Resource: * are removed.
