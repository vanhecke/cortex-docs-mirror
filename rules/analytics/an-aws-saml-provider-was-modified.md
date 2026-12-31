# An AWS SAML provider was modified
Sev: Informational
Tactic: Initial Access (TA0001); Defense Impairment (TA0112)
Tech: Trusted Relationship (T1199); Modify Authentication Process (T1556)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-saml-provider-was-modified

## Description

An AWS SAML provider was modified.

## Attacker's goals

Gain privileged access to AWS accounts.

## Investigative actions

Check what changes were made to the SAML provider.
