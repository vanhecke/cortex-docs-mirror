# Massive upload to a rare storage or mail domain
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Web Service (T1567); Exfiltration Over Web Service: Exfiltration to Cloud Storage (T1567.002)
ReqData: Palo Alto Networks Firewall EAL Logs; Palo Alto Networks Firewall threat Logs; XDR Agent
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/massive-upload-to-a-rare-storage-or-mail-domain

## Description

A large amount of data was transferred to an external site that is used for mail or storage. This behavior may indicate data exfiltration.

## Attacker's goals

A user uploaded an abnormal amount of data to a file sharing service. This activity might indicate an attempt to exfiltrate files and data from the organization.

## Investigative actions

Check for any other suspicious activity related to the host and the user involved in the alert. Identify the user uploading the data to determine if the transfer is sanctioned.

## Variations (fields that differ from the rule above)

### A user uploaded over 500 MB to a rare storage or mail domain
Sev: Low

**Description:**
A user uploaded over 500 MB to a file sharing service that is rarely accessed by them or anyone else in the organization.
