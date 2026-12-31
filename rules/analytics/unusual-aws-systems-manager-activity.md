# Unusual AWS systems manager activity
Sev: Informational
Tactic: Discovery (TA0007); Lateral Movement (TA0008)
Tech: Cloud Service Discovery (T1526); Remote Services: Cloud Services (T1021.007)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: SSM Remote Management Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-aws-systems-manager-activity

## Description

A cloud identity performed an SSM operation for the first time.

## Attacker's goals

Manipulate SSM operations to take control over EC2 instances and strengthen the foothold in the cloud environment of the organization, by running critical operating system commands, manipulating the parameters store, and patch management configuration.

## Investigative actions

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive SSM operation that it shouldn't.
