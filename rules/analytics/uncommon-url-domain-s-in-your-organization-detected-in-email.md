# Uncommon URL domain(s) in your organization detected in email

ID: analytics/uncommon-url-domain-s-in-your-organization-detected-in-email
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566), User Execution (T1204)
Tactics: Initial Access (TA0001), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

We have identified unpopular domain(s) in URL(s) within this email.

## Goal

Trick the user into engaging with a URL(s), aiming to extract information or establish access to the network.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: External email with a first-seen URL domain(s) in your organization in the last 30 days

Name: External email with a first-seen URL domain(s) in your organization in the last 30 days

## Variation 2: Internal email with a first-seen URL domain(s) in your organization in the last 30 days

Name: Internal email with a first-seen URL domain(s) in your organization in the last 30 days

## Variation 3: Outbound email with a first-seen URL domain(s) in your organization in the last 30 days

Name: Outbound email with a first-seen URL domain(s) in your organization in the last 30 days
