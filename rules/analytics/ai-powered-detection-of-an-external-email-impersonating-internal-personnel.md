# AI-powered detection of an external email impersonating internal personnel
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Employee Impersonation, Spear Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/ai-powered-detection-of-an-external-email-impersonating-internal-personnel

## Description

Potential email attempting to impersonate an internal user has been detected. The sender presents the name of an internal user - in the display name, the email signature, or the sender address - while sending from an external address with no established link to that user, suggesting a possible impersonation attempt targeting an internal user.

## Attacker's goals

Impersonate internal users or familiar individuals and trick them into clicking on malicious links or attachments.

## Investigative actions

Check the email address for any unusual spellings, missing letters, or unknown domains. Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### AI-powered detection of an external email impersonating internal personnel, using a public provider
