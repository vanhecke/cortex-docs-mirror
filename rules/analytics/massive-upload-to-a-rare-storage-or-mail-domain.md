# Massive upload to a rare storage or mail domain

ID: analytics/massive-upload-to-a-rare-storage-or-mail-domain
Severity: Informational
Type: analytics
MITRE: Exfiltration Over Web Service (T1567), Exfiltration Over Web Service: Exfiltration to Cloud Storage (T1567.002)
Tactics: Exfiltration (TA0010)
Data sources: Palo Alto Networks Firewall EAL Logs, Palo Alto Networks Firewall threat Logs, XDR Agent
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response

A large amount of data was transferred to an external site that is used for mail or storage. This behavior may indicate data exfiltration.

## Goal

A user uploaded an abnormal amount of data to a file sharing service. This activity might indicate an attempt to exfiltrate files and data from the organization.

## Response

Check for any other suspicious activity related to the host and the user involved in the alert. Identify the user uploading the data to determine if the transfer is sanctioned.

## Variation 1: A user uploaded over 500 MB to a rare storage or mail domain

Name: A user uploaded over 500 MB to a rare storage or mail domain
Severity: Low
Description: A user uploaded over 500 MB to a file sharing service that is rarely accessed by them or anyone else in the organization.
