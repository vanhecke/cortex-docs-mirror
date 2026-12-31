# AWS Transfer Family server created
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-transfer-family-server-created

## Description

A cloud identity created server using AWS Transfer Family service.

## Attacker's goals

Attacker is trying to exfiltrate data out of AWS storage services.

## Investigative actions

Check if the AWS Transfer Family service is used by your organization. Check if {identity_name} created a server using this service before. Check which storage instances were affected by {transfer_server_id} server.

## Variations (fields that differ from the rule above)

### Unusual cloud transfer service activity
Sev: Low

**Investigative actions:**
Check if {identity_name} was involved in additional suspicious activity. Check which storage instances were affected by {transfer_server_id} server.
