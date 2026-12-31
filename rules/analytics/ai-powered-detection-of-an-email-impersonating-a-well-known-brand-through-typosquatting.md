# AI-powered detection of an email impersonating a well-known brand through typosquatting
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/ai-powered-detection-of-an-email-impersonating-a-well-known-brand-through-typosquatting

## Description

The sender identity, a URL or a recipient domain in the email uses a deliberately misspelled version of a well-known brand's domain or name.

## Attacker's goals

Impersonate a well-known brand to trick recipients into revealing credentials, clicking links or downloading an attachment.

## Investigative actions

Compare the sender domain, display name, URL domains and recipient domains against the impersonated brand's legitimate domains. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
