# Unusual AWS systems manager activity

ID: analytics/unusual-aws-systems-manager-activity
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Service Discovery (T1526), Remote Services: Cloud Services (T1021.007)
Tactics: Discovery (TA0007), Lateral Movement (TA0008)
Data sources: AWS Audit Log
Modules: Cloud
Tags: SSM Remote Management Analytics

A cloud identity performed an SSM operation for the first time.

## Goal

Manipulate SSM operations to take control over EC2 instances and strengthen the foothold in the cloud environment of the organization, by running critical operating system commands, manipulating the parameters store, and patch management configuration.

## Response

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive SSM operation that it shouldn't.
