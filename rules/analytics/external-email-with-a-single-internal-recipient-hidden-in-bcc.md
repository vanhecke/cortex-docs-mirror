# External email with a single internal recipient hidden in BCC
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/external-email-with-a-single-internal-recipient-hidden-in-bcc

## Description

External email with mailbox owner hidden in BCC as the only internal recipient.

## Attacker's goals

BCC enables sending the same email to multiple hidden recipients without revealing them to each other.

## Investigative actions

Review the headers and content for patterns or anomalies. Assess the email's context and attack techniques to determine the potential risk. Investigate if similar patterns have occurred recently across the organization.

## Variations (fields that differ from the rule above)

### External email with only a hidden internal BCC recipient

**Description:**
External email with no visible recipients, mailbox owner is hidden in BCC.
