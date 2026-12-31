# An operation was performed by an identity from a domain that was not seen in the organization
Sev: Low
Tactic: Initial Access (TA0001)
Tech: External Remote Services (T1133)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: OCI Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-operation-was-performed-by-an-identity-from-a-domain-that-was-not-seen-in-the-organization

## Description

An operation was performed by an identity. This identity belongs to a domain that was not seen in the organization before.

## Attacker's goals

Gain their initial foothold within the organization and explore the environment to achieve their target.

## Investigative actions

Investigate the external domain name. Check The cloud identity activity in the organization.

## Variations (fields that differ from the rule above)

### An operation was performed by an identity from a domain that was not seen in the tenant
