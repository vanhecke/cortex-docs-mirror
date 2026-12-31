# First seen Resent-From address in the organization
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/first-seen-resent-from-address-in-the-organization

## Description

An email was received with a Resent-From address that has not been observed in the organization in the last 30 days. Since the Resend mechanism should be constant and repetitive, a first-seen Resent-From address may indicate early phases of an attack, or a new user that configures a forwarding rule (by resent headers) to his organization's mailbox.

## Attacker's goals

Leverage the resend mechanism to bypass email security controls Deliver phishing or malicious payloads through a seemingly legitimate email forwarding chain Compromise internal accounts and use them to resend malicious content.

## Investigative actions

Verify whether the Resent-From address is known and legitimate within the organization. Check if the Resent-From address belongs to a public email provider, which may indicate an external threat. Review the email content for suspicious links, attachments, or social engineering attempts. Investigate the original sender and the full email chain for signs of tampering.

## Variations (fields that differ from the rule above)

### First-seen Resent-From address from a public email provider
Sev: Low

### First-seen Resent-From internal address in the organization
Sev: Low

### First-seen Resent-From distribution list in the organization
Sev: Low
