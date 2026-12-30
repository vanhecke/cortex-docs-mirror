# Email contains URL delivering high-risk file type

ID: analytics/email-contains-url-delivering-high-risk-file-type
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Link (T1566.002), User Execution: Malicious File (T1204.002)
Tactics: Initial Access (TA0001), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

Emails with URLs linking to file types commonly blocked by email vendors due to their use in malware delivery.

## Goal

To bypass attachment-based blocking by delivering malware or exploiting payloads via URLs pointing to file types commonly blocked by email vendors.

## Response

Review the URLs and determine if they host executable or script-based content. Check threat intelligence sources for reputation or known associations with malware. Investigate whether any users clicked the URL or downloaded the file. Analyze the file content using sandbox or static analysis tools.

## Variation 1: External email with URL delivers blocked file types

Name: External email with URL delivers blocked file types
Severity: Low
