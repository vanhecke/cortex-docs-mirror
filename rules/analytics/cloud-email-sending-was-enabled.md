# Cloud email sending was enabled
Sev: Informational
Tactic: Resource Development (TA0042)
Tech: Compromise Accounts: Email Accounts (T1586.002)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-email-sending-was-enabled

## Description

Cloud email sending was enabled for the cloud account.

## Attacker's goals

Use the existing account to send phishing or spread malware.

## Investigative actions

Check if the identity has performed any email-related operations in the past. Check if this account should be used for email sending.

## Variations (fields that differ from the rule above)

### Cloud email sending was enabled by an unusual identity
Sev: Low

**Description:**
Cloud email sending was enabled for the cloud account. The identity was not seen performing any operations in SES in the last 30 days.
