# Cloud access key creation

ID: analytics/cloud-access-key-creation
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

Cloud access key creation by a cloud identity.

## Goal

Persist in the environment.

## Response

investigate the identity who created the access keys. Check the access key activity in the organization.

## Variation 1: Cloud access key creation with anomalous indicators

Name: Cloud access key creation with anomalous indicators
Severity: Medium

## Variation 2: Successful access key creation by an unusual identity type

Name: Successful access key creation by an unusual identity type

## Variation 3: Unusual successful cloud access key creation

Name: Unusual successful cloud access key creation
