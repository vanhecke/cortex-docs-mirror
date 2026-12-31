# Microsoft Teams Asset Contains Sensitive Data that is Shared Externally
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: MICROSOFT_TEAMS_PERSONAL_WORKSPACE; MICROSOFT_TEAMS_WORKSPACE
Clouds: MICROSOFT_OFFICE_365
FID: 80000034
FType: Asset contains a File that is shared with External User
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/microsoft-teams-asset-contains-sensitive-data-that-is-shared-externally

## Description

This rule detects Microsoft Teams workspaces where files containing sensitive data are shared with external (guest) users. Organizations should restrict guest access and external sharing on the backing SharePoint/OneDrive storage.

## Remediation

Remediation Instructions: For channel files: open the team → 'Manage team' → 'Members' → remove guest members; then 'Files' tab → 'Manage access' → remove external entries. For chat files: OneDrive → 'Microsoft Teams Chat Files' → 'Manage access' → remove guests and external links. Alternatively, restrict tenant-wide via Teams admin center (Guest/External access) and SharePoint admin center (Policies → Sharing).
