# Unusual app.n8n.cloud URL(s) in email
Sev: Informational
Tactic: Initial Access (TA0001); Execution (TA0002)
Tech: Phishing: Spearphishing Link (T1566.002); User Execution (T1204)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Malicious URLs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/unusual-app-n8n-cloud-url-s-in-email

## Description

The email contains unusual app.n8n.cloud URL(s) for the mailbox owner.

## Attacker's goals

Trick the user into interacting with a malicious n8n workflow automation link, potentially leading to credential harvesting, data exfiltration, or malware delivery.

## Investigative actions

Examine the n8n workflow URL to determine if it leads to a legitimate automation or a phishing page. Check the sender's communication history within the organization. Verify whether the mailbox owner or organization commonly uses n8n cloud workflows. Analyze whether similar n8n cloud links were sent to other users in the organization.

## Variations (fields that differ from the rule above)

### Unusual app.n8n.cloud URL(s) in email for organization
Sev: Low

**Description:**
The email contains unusual app.n8n.cloud URL(s) for the organization.
