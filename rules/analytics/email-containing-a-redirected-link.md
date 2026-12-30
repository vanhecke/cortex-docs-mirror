# Email containing a redirected link

ID: analytics/email-containing-a-redirected-link
Severity: Informational
Type: analytics_bioc
MITRE: Hide Artifacts (T1564), User Execution (T1204)
Tactics: Stealth (TA0005), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

An email with a redirected link has been detected.

## Goal

Attackers can use link redirection to disguise malicious URLs.

## Response

Carefully analyze the full redirection chain. Be cautious with this process, as clicking on links can pose security risks. Use URL reputation services to check if the final destination or any of the intermediate URLs are known to be malicious or associated with phishing. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: Email containing a redirected link with multiple redirections

Name: Email containing a redirected link with multiple redirections
Description: An email with a redirected link has been detected. The email contains at least one redirected link with multiple redirection patterns, which is concerning as it can obscure malicious URLs and evade security filters.
