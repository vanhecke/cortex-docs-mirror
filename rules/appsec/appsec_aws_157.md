# RDS instances do not have Multi-AZ enabled misconfiguration detected in code

ID: appsec/appsec_aws_157
Severity: Low
Tags: cortex-cloud, appsec

Amazon RDS Multi-AZ deployments provide enhanced availability for databases within a single region. In the event of a planned or unplanned outage of your DB instance, Amazon RDS automatically switches to a standby replica in another Availability Zone if you have enabled Multi-AZ. RDS Multi-AZ deployments offer the following benefits: Enhanced durability. Increased availability. Protection of your database performance. Automatic failover.

## Response

Resource: AWS::RDS::DBInstance Arguments: Properties.MultiAZ Resources: MyDBEnabled: Type: 'AWS::RDS::DBInstance' Properties: ... + MultiAZ: true
