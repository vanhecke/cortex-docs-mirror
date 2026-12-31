# Sensitive Data Asset Shared with External Account
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: AMAZON_DYNAMODB_TABLE; RDS_DATABASE_CLUSTER; RDS_DATABASE_INSTANCE; S3_BUCKET
Clouds: AWS
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1078 (T1078)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-data-asset-shared-with-external-account

## Description

This rule detects data assets containing sensitive information that are shared with external accounts. Allowing cross-account access can expose sensitive data to unauthorized parties. Organizations should limit access to trusted internal accounts only.

## Remediation

Manual steps: S3 Bucket - Review and Remove External Access from S3 Bucket Policy: Navigate to the S3 console in AWS. Select the bucket {entity} that contains sensitive data. Go to the Permissions tab. Under Bucket policy, click Edit. Review the bucket policy and identify statements that grant access to external accounts (look for Principal values with external AWS account IDs). Remove or modify policy statements that allow access from external AWS accounts or principals. Click Save changes to apply the updated policy. RDS Database Instance - Review and Remove External Access from RDS Database Instance Policy: Navigate to the RDS console in AWS. Select Databases from the left navigation pane. Click on the database instance {entity} that contains sensitive data. Go to the Configuration tab and scroll to the Security section. Review the security group rules and identify any rules that allow access from external accounts or IP ranges. Click on the security group to modify it, then remove or restrict rules that grant access to external entities. Click Save rules to apply the changes. RDS Database Cluster - Review and Remove External Access from RDS Database Cluster Policy: Navigate to the RDS console in AWS. Select Databases from the left navigation pane. Click on the database cluster {entity} that contains sensitive data. Go to the Configuration tab and scroll to the Security section. Review the security group rules and identify any rules that allow access from external accounts or IP ranges. Click on the security group to modify it, then remove or restrict rules that grant access to external entities. Click Save rules to apply the changes. Amazon DynamoDB Table - Review and Remove External Access from DynamoDB Table Policy: Navigate to the DynamoDB console in AWS. Select Tables from the left navigation pane. Click on the table {entity} that contains sensitive data. Go to the Additional settings tab. Scroll to the Resource-based policy section and click Edit. Review the resource-based policy and identify statements that grant access to external accounts (look for Principal values with external AWS account IDs). Remove or modify policy statements that allow access from external AWS accounts or principals. Click Save to apply the updated policy.
