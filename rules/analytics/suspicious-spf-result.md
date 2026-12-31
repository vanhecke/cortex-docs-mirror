# Suspicious SPF Result
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Spoofing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/suspicious-spf-result

## Description

The email has a suspicious SPF result of fail, soft fail, or policy, which may indicate a potential domain misconfiguration or spoofing.

## Attacker's goals

Impersonate internal users or familiar individuals. Trick users into clicking on malicious links or attachments.

## Investigative actions

Check the email address for any unusual spellings. Check the email address for any missing letters. Verify the sender's domain to confirm its legitimacy. Examine the sender's IP address and reputation. Verify the domain's connection to the IP address and investigate the reason SPF didn't pass. Verify whether the sender's IP address has appeared in different log sources before. Verify if the sender's IP address is identifiable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Internal domain SPF deviation

**Description:**
An email was sent from an internal root domain that has historically passed SPF checks, but returned a suspicious SPF result of fail, soft fail, or policy for the first time in the past 30 days. This deviation may indicate an attempt to spoof or impersonate a trusted internal sender, a tactic commonly associated with BEC and internal phishing. Such a sudden SPF outcome from a typically trusted domain warrants further investigation.

### Known domain SPF deviation

**Description:**
An email was sent from a domain that has historically passed SPF checks, but returned a suspicious SPF result of fail, soft fail, or policy for the first time in the past 30 days. This deviation may indicate an attempt to spoof or impersonate a legitimate external sender. Such a sudden SPF outcome from a previously trusted external domain warrants further investigation.
