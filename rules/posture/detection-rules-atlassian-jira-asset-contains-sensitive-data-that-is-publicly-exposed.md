# Atlassian Jira Asset Contains Sensitive Data that is Publicly Exposed
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: ATLASSIAN_JIRA_PROJECT
Clouds: ATLASSIAN
FID: 80000033
FType: Asset contains a File that is publicly exposed
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/atlassian-jira-asset-contains-sensitive-data-that-is-publicly-exposed

## Description

This rule detects Atlassian Jira projects that contain sensitive data and are publicly accessible. Anonymous project access allows anyone on the internet to read the content, increasing the risk of unauthorized access, data breaches, and compliance violations. Organizations should keep Jira projects private and remove anonymous access from the project.

## Remediation

Remediation Instructions: Sign in to Jira as a project admin. Project settings → View Space Settings → Permissions → Actions → Edit Permissions, set the access level to 'Private' and remove anonymous / public access. Verify the project is unreachable from a signed-out browser session.
