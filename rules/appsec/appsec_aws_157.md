# RDS instances do not have Multi-AZ enabled misconfiguration detected in code
RuleID: APPSEC_AWS_157
Sev: LOW
Cat: Storage
Subcat: Redundancy
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-157

## Impact

Amazon RDS Multi-AZ deployments provide enhanced availability for databases within a single region. In the event of a planned or unplanned outage of your DB instance, Amazon RDS automatically switches to a standby replica in another Availability Zone if you have enabled Multi-AZ. RDS Multi-AZ deployments offer the following benefits: Enhanced durability. Increased availability. Protection of your database performance. Automatic failover.

## How to Fix

Resource: AWS::RDS::DBInstance Arguments: Properties.MultiAZ Resources: MyDBEnabled: Type: 'AWS::RDS::DBInstance' Properties: ... + MultiAZ: true
