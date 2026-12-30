# AWS Transfer Family server created

ID: analytics/aws-transfer-family-server-created
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Data Detection & Response

A cloud identity created server using AWS Transfer Family service.

## Goal

Attacker is trying to exfiltrate data out of AWS storage services.

## Response

Check if the AWS Transfer Family service is used by your organization. Check if {identity_name} created a server using this service before. Check which storage instances were affected by {transfer_server_id} server.

## Variation 1: Unusual cloud transfer service activity

Name: Unusual cloud transfer service activity
Severity: Low
Response: Check if {identity_name} was involved in additional suspicious activity. Check which storage instances were affected by {transfer_server_id} server.
