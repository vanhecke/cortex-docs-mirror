# EC2 backdoor created with newly added external SSH or RDP access

ID: analytics/ec2-backdoor-created-with-newly-added-external-ssh-or-rdp-access
Severity: High
Type: analytics
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

EC2 instance created with an administrator instance profile and a newly added external SSH or RDP access.

## Goal

Create a reliable backdoor as an EC2 instance reachable from the attacker's IP address. Persistence relies on logging into the instance to obtain its instance-profile credentials and pivot into the AWS account. This requires the instance to be externally reachable over SSH or RDP and to have a public IP address.

## Response

Identify the instance profile used and which security groups were modified to allow external access. Analyze the identity that created the EC2 instance and instance profile, and any other actions it performed. Correlate with other suspicious activity from the instance profile or originating from the instance IP.

## Variation 1: EC2 backdoor created with a newly added external SSH or RDP access by a rarely used identity

Name: EC2 backdoor created with a newly added external SSH or RDP access by a rarely used identity
