# A Google Workspace identity used the security investigation tool
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories (T1213); Email Collection (T1114)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-google-workspace-identity-used-the-security-investigation-tool

## Description

A Google Workspace identity used the security investigation tool The Google Workspace security investigation tool can be abused to access sensitive data.

## Attacker's goals

Access sensitive data.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Determine what data was accessed using the security investigation tool.

## Variations (fields that differ from the rule above)

### A suspicious Google Workspace identity used the security investigation tool
Sev: Low
