# An AWS EC2 instance containing sensitive data was exported
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Stealth Tactics, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Days
src: analytics-alerts/alerts-by-name/an-aws-ec2-instance-containing-sensitive-data-was-exported

## Description

A EC2 instance was exported to an S3 bucket. The instance was found to contain sensitive data.

## Attacker's goals

An attack may exfiltrate data from an EC2 instance to an S3 bucket outside the account.

## Investigative actions

Check the identity that exported the instance. Check to which S3 bucket the EC2 was exported into. Check the S3 bucket permission and policy.
