# Email containing a redirected link
Sev: Informational
Tactic: Stealth (TA0005); Execution (TA0002)
Tech: Hide Artifacts (T1564); User Execution (T1204)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Malicious URLs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/email-containing-a-redirected-link

## Description

An email with a redirected link has been detected.

## Attacker's goals

Attackers can use link redirection to disguise malicious URLs.

## Investigative actions

Carefully analyze the full redirection chain. Be cautious with this process, as clicking on links can pose security risks. Use URL reputation services to check if the final destination or any of the intermediate URLs are known to be malicious or associated with phishing. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Email containing a redirected link with multiple redirections

**Description:**
An email with a redirected link has been detected. The email contains at least one redirected link with multiple redirection patterns, which is concerning as it can obscure malicious URLs and evade security filters.
