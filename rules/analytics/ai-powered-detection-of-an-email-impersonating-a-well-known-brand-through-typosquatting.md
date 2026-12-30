# AI-powered detection of an email impersonating a well-known brand through typosquatting

ID: analytics/ai-powered-detection-of-an-email-impersonating-a-well-known-brand-through-typosquatting
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email

The sender identity, a URL or a recipient domain in the email uses a deliberately misspelled version of a well-known brand's domain or name.

## Goal

Impersonate a well-known brand to trick recipients into revealing credentials, clicking links or downloading an attachment.

## Response

Compare the sender domain, display name, URL domains and recipient domains against the impersonated brand's legitimate domains. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
