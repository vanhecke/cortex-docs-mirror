# Suspicious DMARC result

ID: analytics/suspicious-dmarc-result
Severity: Informational
Type: analytics_bioc
MITRE: Social Engineering: Impersonation (T1684.001)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Spoofing

The email has a suspicious DMARC result of either fail or none, which may indicate a potential domain misconfiguration or spoofing.

## Goal

Impersonate internal users or familiar individuals. Trick users into clicking on malicious links or attachments.

## Response

Check the email address for any unusual spellings. Check the email address for any missing letters. Check the reason DMARC didn't pass and the action. Check if the email was delivered to the recipients based on the action taken, even though DMARC did not pass. Verify whether the sender's IP address has appeared in different log sources before and its reputation. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: DMARC deviation from historically compliant domain

Name: DMARC deviation from historically compliant domain
Description: An email was sent from a domain that has historically passed DMARC checks but returned a suspicious DMARC result of either fail or none for the first time in the past 30 days. This deviation may indicate an attempt to spoof or impersonate a legitimate external sender. Such sudden DMARC outcome from a previously trusted external domain warrants further investigation.

## Variation 2: DMARC failed with non-enforcing policy

Name: DMARC failed with non-enforcing policy
Description: An email was received with DMARC=fail and policy=none, meaning the message failed both SPF and DKIM identifier alignment checks, but no enforcement action (quarantine or reject) was requested by the sending domain. This may indicate an overly permissive DMARC configuration on the sender side and could allow unauthenticated messages to reach users' inboxes. Such configurations are often exploited in phishing or spoofing campaigns, and should be treated with caution.
