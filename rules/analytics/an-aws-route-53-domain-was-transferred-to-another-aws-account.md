# An AWS Route 53 domain was transferred to another AWS account
Sev: Informational
Tactic: Resource Development (TA0042)
Tech: Acquire Infrastructure: Domains (T1583.001)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-route-53-domain-was-transferred-to-another-aws-account

## Description

An AWS Route 53 domain was transferred to another AWS account.

## Attacker's goals

Gain access to DNS records and abuse them for malicious purposes.

## Investigative actions

Check if the domain transfer was done by an authorized user.
