# External SaaS file-sharing activity
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Cloud Storage (T1530)
ReqData: Box Audit Log; DropBox; Google Workspace Audit Logs; Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/external-saas-file-sharing-activity

## Description

A user shared files from within a SaaS service to an external domain.

## Attacker's goals

An attacker may share files from a SaaS service to exfiltrate sensitive data.

## Investigative actions

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Determine if the files are shared with users outside the organization and if the recipients are familiar. Review the files that were shared to determine if they contain sensitive data. Analyze the file types that were shared. Monitor the account for any further suspicious actions.

## Variations (fields that differ from the rule above)

### SaaS external file sharing to an abnormal domain
Sev: Low

**Description:**
A user shared files to an external domain, which the organization does not typically share files with.
