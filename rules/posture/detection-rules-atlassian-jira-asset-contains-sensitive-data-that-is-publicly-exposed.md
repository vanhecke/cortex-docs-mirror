# Atlassian Jira Asset Contains Sensitive Data that is Publicly Exposed

ID: posture/detection-rules-atlassian-jira-asset-contains-sensitive-data-that-is-publicly-exposed
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Atlassian Jira projects that contain sensitive data and are publicly accessible. Anonymous project access allows anyone on the internet to read the content, increasing the risk of unauthorized access, data breaches, and compliance violations. Organizations should keep Jira projects private and remove anonymous access from the project.

## Response

Remediation Instructions: Sign in to Jira as a project admin. Project settings → View Space Settings → Permissions → Actions → Edit Permissions, set the access level to 'Private' and remove anonymous / public access. Verify the project is unreachable from a signed-out browser session.
