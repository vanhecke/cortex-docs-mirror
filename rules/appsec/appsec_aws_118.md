# AWS Amazon RDS instances Enhanced Monitoring is disabled misconfiguration detected in code

ID: appsec/appsec_aws_118
Severity: Low
Tags: cortex-cloud, appsec

This rule ensures that enhanced monitoring is enabled for Amazon RDS instances. Enhanced monitoring provides detailed metrics in real-time for the operating system that your DB instance runs on, which helps in identifying and diagnosing performance issues. This rule checks whether the MonitoringInterval property is set to a valid value for enabling enhanced monitoring.

## Response

To fix this issue, ensure that the MonitoringInterval property in the AWS::RDS::DBInstance resource is set to a valid value (1, 5, 10, 15, 30, or 60 seconds). Example: Resources: MyRDSInstance: Type: AWS::RDS::DBInstance Properties: DBInstanceIdentifier: example-instance + MonitoringInterval: 60 ...
