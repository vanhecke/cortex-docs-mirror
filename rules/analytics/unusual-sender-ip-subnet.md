# Unusual sender IP subnet

ID: analytics/unusual-sender-ip-subnet
Severity: Informational
Type: analytics_bioc
MITRE: Social Engineering: Impersonation (T1684.001)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Spoofing

This IP address has not been observed in correlation with the sender's fully qualified domain name within the last 30 days.

## Goal

Disguise the email's origin by spoofing the received header to appear as a trusted sender, impersonating a trusted source, aims to mislead recipients into disclosing private data or performing unsafe acts.

## Response

Review the email's received headers, to trace its path and spot spoofing signs. Examine the sender's IP address and domain reputation. Closely inspect the email content for malicious links, attachments, or requests for sensitive information. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: Unusual sender IP subnet associated with infrastructure or tunneling services

Name: Unusual sender IP subnet associated with infrastructure or tunneling services

## Variation 2: Unusual sender IP subnet associated with internal sender

Name: Unusual sender IP subnet associated with internal sender
