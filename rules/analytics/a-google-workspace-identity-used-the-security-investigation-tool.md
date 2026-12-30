# A Google Workspace identity used the security investigation tool

ID: analytics/a-google-workspace-identity-used-the-security-investigation-tool
Severity: Informational
Type: analytics_bioc
MITRE: Data from Information Repositories (T1213), Email Collection (T1114)
Tactics: Collection (TA0009)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

A Google Workspace identity used the security investigation tool The Google Workspace security investigation tool can be abused to access sensitive data.

## Goal

Access sensitive data.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Determine what data was accessed using the security investigation tool.

## Variation 1: A suspicious Google Workspace identity used the security investigation tool

Name: A suspicious Google Workspace identity used the security investigation tool
Severity: Low
