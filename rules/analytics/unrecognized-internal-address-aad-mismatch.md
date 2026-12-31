# Unrecognized internal address (AAD mismatch)
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Employee Impersonation, Spear Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/unrecognized-internal-address-aad-mismatch

## Description

An email was received from an address using an internal domain, but the sender is not found in Active Directory. This may indicate an impersonation attempt or domain spoofing.

## Attacker's goals

The attacker aims to impersonate an internal user to gain trust, bypass security controls, and potentially extract sensitive information or distribute malicious content through internal-looking emails.

## Investigative actions

Verify if the sender address exists in Active Directory. Check historical email activity from the spoofed address. Review email headers for spoofing indicators (SPF, DKIM, DMARC failures). Identify if recipients engaged with the email (clicked links, downloaded attachments). Correlate with other alerts involving the same sender or domain.
