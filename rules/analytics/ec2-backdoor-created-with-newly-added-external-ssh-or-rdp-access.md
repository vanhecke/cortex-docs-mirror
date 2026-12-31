# EC2 backdoor created with newly added external SSH or RDP access
Sev: High
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ec2-backdoor-created-with-newly-added-external-ssh-or-rdp-access

## Description

EC2 instance created with an administrator instance profile and a newly added external SSH or RDP access.

## Attacker's goals

Create a reliable backdoor as an EC2 instance reachable from the attacker's IP address. Persistence relies on logging into the instance to obtain its instance-profile credentials and pivot into the AWS account. This requires the instance to be externally reachable over SSH or RDP and to have a public IP address.

## Investigative actions

Identify the instance profile used and which security groups were modified to allow external access. Analyze the identity that created the EC2 instance and instance profile, and any other actions it performed. Correlate with other suspicious activity from the instance profile or originating from the instance IP.

## Variations (fields that differ from the rule above)

### EC2 backdoor created with a newly added external SSH or RDP access by a rarely used identity
