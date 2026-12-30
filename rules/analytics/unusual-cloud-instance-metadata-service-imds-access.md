# Unusual cloud Instance Metadata Service (IMDS) access

ID: analytics/unusual-cloud-instance-metadata-service-imds-access
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Cloud Instance Metadata API (T1552.005)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Cloud
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics

A request to cloud Instance Metadata Service (IMDS) was made by an unusual process. This process does not usually access the Instance Metadata Service. An attacker may extract cloud compute tokens to gain access to a cloud environment.

## Goal

Extract sensitive cloud compute tokens to access restricted cloud resources.

## Response

Determine whether a web service was involved and if it was exploited to execute this technique. Identify any additional commands that were executed. Review the permissions assigned to the target machine to identify which resources may be affected. Examine related compute activity in the cloud audit logs.

## Variation 1: Unusual cloud Instance Metadata Service (IMDS) access from a lightweight JavaScript runtime executing a script

Name: Unusual cloud Instance Metadata Service (IMDS) access from a lightweight JavaScript runtime executing a script
Severity: Medium

## Variation 2: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known Windows web service

Name: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known Windows web service
Severity: Medium

## Variation 3: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known web service

Name: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known web service
Severity: Medium

## Variation 4: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known Windows shell process

Name: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known Windows shell process
Severity: Medium

## Variation 5: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known shell process

Name: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known shell process
Severity: Medium

## Variation 6: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known Windows scripting process

Name: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known Windows scripting process
Severity: Medium

## Variation 7: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known scripting process

Name: Unusual cloud Instance Metadata Service (IMDS) access from an unusual known scripting process
Severity: Low
