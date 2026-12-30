# Moniker link detected in URL(s)

ID: analytics/moniker-link-detected-in-url-s
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Link (T1566.002), User Execution: Malicious Link (T1204.001), Forced Authentication (T1187)
Tactics: Initial Access (TA0001), Execution (TA0002), Credential Access (TA0006)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

A Moniker link was detected within the email's body. The link has the convention of a Moniker link (CVE-2024-21413) correlated to a suspicious URL scheme.

## Goal

Trick the user on clicking the link, while avoiding detection.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: A suspicious Moniker link, SMB and suspicious extension detected

Name: A suspicious Moniker link, SMB and suspicious extension detected
Severity: Medium

## Variation 2: A suspicious Moniker link pointing to SMB detected

Name: A suspicious Moniker link pointing to SMB detected
Severity: Low
