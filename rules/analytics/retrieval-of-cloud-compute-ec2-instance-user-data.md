# Retrieval of cloud compute EC2 instance user data

ID: analytics/retrieval-of-cloud-compute-ec2-instance-user-data
Severity: Informational
Type: analytics_bioc
MITRE: Automated Collection (T1119)
Tactics: Collection (TA0009)
Data sources: AWS Audit Log
Modules: Cloud

A cloud compute instance user data was retrieved, which may contain startup scripts, configuration parameters, or sensitive information associated with the instance.

## Goal

Access sensitive instance metadata or startup scripts.

## Response

Verify whether this action is expected. Inspect the user data script for sensitive data.

## Variation 1: Unusual Retrieval of cloud compute instance user data

Name: Unusual Retrieval of cloud compute instance user data
Severity: Low
