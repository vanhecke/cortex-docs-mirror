# Unusual display name in From header
Sev: Informational
Tactic: Reconnaissance (TA0043); Initial Access (TA0001)
Tech: Phishing for Information (T1598); Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-display-name-in-from-header

## Description

An email was detected with an unusual display name in the From header.

## Attacker's goals

Evade defenses and hide potential malicious data inside the email display name.

## Investigative actions

Analyze the email further to determine the source of the anomaly and what can be done about it.

## Variations (fields that differ from the rule above)

### Unusual display name in the From header containing an embedded URL
Sev: Low

**Description:**
An email was detected with an unusual sender display name in the From header containing an embedded URL.

### Unusual display name in the From header that is identical to the email address

**Description:**
An email was detected where the display name in the From header is unusual and matches the sender email address.
