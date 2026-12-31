# Retrieval of cloud compute EC2 instance user data
Sev: Informational
Tactic: Collection (TA0009)
Tech: Automated Collection (T1119)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/retrieval-of-cloud-compute-ec2-instance-user-data

## Description

A cloud compute instance user data was retrieved, which may contain startup scripts, configuration parameters, or sensitive information associated with the instance.

## Attacker's goals

Access sensitive instance metadata or startup scripts.

## Investigative actions

Verify whether this action is expected. Inspect the user data script for sensitive data.

## Variations (fields that differ from the rule above)

### Unusual Retrieval of cloud compute instance user data
Sev: Low
