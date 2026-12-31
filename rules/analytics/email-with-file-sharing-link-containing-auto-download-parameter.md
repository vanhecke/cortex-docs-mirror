# Email with file-sharing link containing auto-download parameter
Sev: Informational
Tactic: Initial Access (TA0001); Execution (TA0002)
Tech: Phishing: Spearphishing Link (T1566.002); User Execution: Malicious File (T1204.002)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Malicious URLs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/email-with-file-sharing-link-containing-auto-download-parameter

## Description

The email contains a link to a file-sharing service that includes parameters likely to trigger automatic download.

## Attacker's goals

The attacker may be attempting to deliver malware or exfiltrate data using auto-download file-sharing links.

## Investigative actions

Analyze the linked file(s) to determine if they pose any security risk. Check the sender's communication history within the organization. Analyze the file reputation using sandbox or threat intelligence sources. Verify whether similar links were sent to other users.

## Variations (fields that differ from the rule above)

### External email with file-sharing link containing auto-download parameter
