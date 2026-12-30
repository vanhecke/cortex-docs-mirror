# An operation was performed by an identity from a domain that was not seen in the organization

ID: analytics/an-operation-was-performed-by-an-identity-from-a-domain-that-was-not-seen-in-the-organization
Severity: Low
Type: analytics_bioc
MITRE: External Remote Services (T1133)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: OCI Analytics

An operation was performed by an identity. This identity belongs to a domain that was not seen in the organization before.

## Goal

Gain their initial foothold within the organization and explore the environment to achieve their target.

## Response

Investigate the external domain name. Check The cloud identity activity in the organization.

## Variation 1: An operation was performed by an identity from a domain that was not seen in the tenant

Name: An operation was performed by an identity from a domain that was not seen in the tenant
