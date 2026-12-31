# Microsoft Teams Asset Contains Sensitive Data that is Publicly Exposed
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: MICROSOFT_TEAMS_PERSONAL_WORKSPACE; MICROSOFT_TEAMS_WORKSPACE
Clouds: MICROSOFT_OFFICE_365
FID: 80000033
FType: Asset contains a File that is publicly exposed
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/microsoft-teams-asset-contains-sensitive-data-that-is-publicly-exposed

## Description

This rule detects Microsoft Teams workspaces (channels/personal chats) where files containing sensitive data are publicly accessible via 'Anyone with the link' on the backing SharePoint/OneDrive storage. Organizations should enforce strict sharing policies to prevent public exposure of sensitive content.

## Remediation

Remediation Instructions: Locate the file in the Teams channel Files tab (channel files live in SharePoint) or in OneDrive → 'Microsoft Teams Chat Files' (chat files). Open 'Manage access' on the file and delete any 'Anyone with the link' entries. Restrict remaining links to 'Specific people' or 'People in '. Alternatively, restrict tenant-wide via SharePoint admin center → Policies → Sharing and Teams admin center → Users → Guest/External access.
