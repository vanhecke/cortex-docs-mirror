# Unusual display name in From header

ID: analytics/unusual-display-name-in-from-header
Severity: Informational
Type: analytics_bioc
MITRE: Phishing for Information (T1598), Phishing (T1566)
Tactics: Reconnaissance (TA0043), Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email

An email was detected with an unusual display name in the From header.

## Goal

Evade defenses and hide potential malicious data inside the email display name.

## Response

Analyze the email further to determine the source of the anomaly and what can be done about it.

## Variation 1: Unusual display name in the From header containing an embedded URL

Name: Unusual display name in the From header containing an embedded URL
Severity: Low
Description: An email was detected with an unusual sender display name in the From header containing an embedded URL.

## Variation 2: Unusual display name in the From header that is identical to the email address

Name: Unusual display name in the From header that is identical to the email address
Description: An email was detected where the display name in the From header is unusual and matches the sender email address.
