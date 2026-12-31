# First-seen email from mailbox owner to external recipient's address in the last 30 days
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Exfiltration, Account Takeover
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-seen-email-from-mailbox-owner-to-external-recipient-s-address-in-the-last-30-days

## Description

Internal sender initiated first-time communication with an external recipient in the last 30 days.

## Attacker's goals

Extracting valuable information outside the company.

## Investigative actions

Check the content of the email that was sent. Review the external recipient address and assess its reputation. Review past emails sent from this mailbox for any suspicious activity. Check for unusual emails sent to this recipient's address. Monitor further action taken, such as accessing to private keys, API tokens and sensitive data.

## Variations (fields that differ from the rule above)

### First-time email to the disposable domain
Sev: Low

**Description:**
Internal sender emailed to external address(es) with disposable domain.

### First-time email from organization's domain with the external recipient's domain in the last 30 days

**Description:**
Internal sender emailed an external address belonging to a domain seen for the first time by the organization domain in the last 30 days.

### First-time email from organization with the external recipient in the last 30 days

**Description:**
Internal sender emailed to external address(es) that first-seen by the the whole organization in the last 30 days.

### First-time email from organization's domain to the external recipient in the last 30 days

**Description:**
Internal sender emailed to external address(es) that first-seen by the organization domain in the last 30 days.

### First-time email from mailbox owner to the external recipient's domain in the last 30 days

**Description:**
Internal sender emailed to external address(es) with domain that first-seen by that sender in the last 30 days.

### First-time outbound email from mailbox owner to multiple external recipients without any internal recipients in the last 30 days

**Description:**
Internal sender emailed first-time to multiple external recipients with no internal recipients included in the last 30 days.
