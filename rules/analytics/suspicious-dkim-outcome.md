# Suspicious DKIM outcome
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Spoofing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/suspicious-dkim-outcome

## Description

The email has a suspicious DKIM result of none, fail, or policy, which may indicate a potential domain misconfiguration or spoofing.

## Attacker's goals

Impersonate trusted email domains to conduct phishing, fraud, or credential theft.

## Investigative actions

Check the email address for any unusual spellings, missing letters, or unknown domains. Examine the sender's IP address and reputation, and check why DKIM didn't pass. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Known domain DKIM deviation

**Description:**
An email was sent from a domain that historically passed DKIM checks, but returned a suspicious DKIM result of fail, none or policy. This deviation may indicate an attempt to spoof or impersonate a legitimate external sender. Such sudden DKIM outcome from a previously trusted external domain warrants further investigation.
