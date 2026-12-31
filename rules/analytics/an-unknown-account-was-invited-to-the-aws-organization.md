# An unknown account was invited to the AWS organization
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-unknown-account-was-invited-to-the-aws-organization

## Description

An unknown account was invited to your AWS organization. The target account was not seen in your tenant for the last 30 days.

## Attacker's goals

Establish persistent access to the compromised cloud account.

## Investigative actions

Identify the invited account ID and ownership. Review additional actions performed by the identity and role.
