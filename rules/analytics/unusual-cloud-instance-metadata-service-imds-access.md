# Unusual cloud Instance Metadata Service (IMDS) access
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Cloud Instance Metadata API (T1552.005)
ReqData: XDR Agent
DetMods: Cloud
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-cloud-instance-metadata-service-imds-access

## Description

A request to cloud Instance Metadata Service (IMDS) was made by an unusual process. This process does not usually access the Instance Metadata Service. An attacker may extract cloud compute tokens to gain access to a cloud environment.

## Attacker's goals

Extract sensitive cloud compute tokens to access restricted cloud resources.

## Investigative actions

Determine whether a web service was involved and if it was exploited to execute this technique. Identify any additional commands that were executed. Review the permissions assigned to the target machine to identify which resources may be affected. Examine related compute activity in the cloud audit logs.

## Variations (fields that differ from the rule above)

### Unusual cloud Instance Metadata Service (IMDS) access from a lightweight JavaScript runtime executing a script
Sev: Medium

### Unusual cloud Instance Metadata Service (IMDS) access from an unusual known Windows web service
Sev: Medium

### Unusual cloud Instance Metadata Service (IMDS) access from an unusual known web service
Sev: Medium

### Unusual cloud Instance Metadata Service (IMDS) access from an unusual known Windows shell process
Sev: Medium

### Unusual cloud Instance Metadata Service (IMDS) access from an unusual known shell process
Sev: Medium

### Unusual cloud Instance Metadata Service (IMDS) access from an unusual known Windows scripting process
Sev: Medium

### Unusual cloud Instance Metadata Service (IMDS) access from an unusual known scripting process
Sev: Low
