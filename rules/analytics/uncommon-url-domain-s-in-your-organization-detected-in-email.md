# Uncommon URL domain(s) in your organization detected in email
Sev: Informational
Tactic: Initial Access (TA0001); Execution (TA0002)
Tech: Phishing (T1566); User Execution (T1204)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Malicious URLs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-url-domain-s-in-your-organization-detected-in-email

## Description

We have identified unpopular domain(s) in URL(s) within this email.

## Attacker's goals

Trick the user into engaging with a URL(s), aiming to extract information or establish access to the network.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### External email with a first-seen URL domain(s) in your organization in the last 30 days

### Internal email with a first-seen URL domain(s) in your organization in the last 30 days

### Outbound email with a first-seen URL domain(s) in your organization in the last 30 days
