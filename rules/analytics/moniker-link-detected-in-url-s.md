# Moniker link detected in URL(s)
Sev: Informational
Tactic: Initial Access (TA0001); Execution (TA0002); Credential Access (TA0006)
Tech: Phishing: Spearphishing Link (T1566.002); User Execution: Malicious Link (T1204.001); Forced Authentication (T1187)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Malicious URLs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/moniker-link-detected-in-url-s

## Description

A Moniker link was detected within the email's body. The link has the convention of a Moniker link (CVE-2024-21413) correlated to a suspicious URL scheme.

## Attacker's goals

Trick the user on clicking the link, while avoiding detection.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### A suspicious Moniker link, SMB and suspicious extension detected
Sev: Medium

### A suspicious Moniker link pointing to SMB detected
Sev: Low
