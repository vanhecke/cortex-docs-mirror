# Email contains URL delivering high-risk file type
Sev: Informational
Tactic: Initial Access (TA0001); Execution (TA0002)
Tech: Phishing: Spearphishing Link (T1566.002); User Execution: Malicious File (T1204.002)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Malicious URLs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/email-contains-url-delivering-high-risk-file-type

## Description

Emails with URLs linking to file types commonly blocked by email vendors due to their use in malware delivery.

## Attacker's goals

To bypass attachment-based blocking by delivering malware or exploiting payloads via URLs pointing to file types commonly blocked by email vendors.

## Investigative actions

Review the URLs and determine if they host executable or script-based content. Check threat intelligence sources for reputation or known associations with malware. Investigate whether any users clicked the URL or downloaded the file. Analyze the file content using sandbox or static analysis tools.

## Variations (fields that differ from the rule above)

### External email with URL delivers blocked file types
Sev: Low
