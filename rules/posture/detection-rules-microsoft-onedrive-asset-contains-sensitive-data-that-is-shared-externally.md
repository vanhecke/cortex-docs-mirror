# Microsoft OneDrive Asset Contains Sensitive Data that is Shared Externally
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: MICROSOFT_ONEDRIVE
Clouds: MICROSOFT_OFFICE_365
FID: 80000034
FType: Asset contains a File that is shared with External User
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/microsoft-onedrive-asset-contains-sensitive-data-that-is-shared-externally

## Description

This rule detects Microsoft OneDrive files containing sensitive data that are shared with users external to the organization. External sharing of sensitive files increases the risk of unauthorized access, data breaches, and compliance violations.

## Remediation

Remediation Instructions: Navigate to OneDrive and sign in. Locate the file identified as shared externally. Open 'Manage access' for the file. Remove any guest (external) users and delete any 'Anyone with the link' or external-org links. Alternatively, restrict tenant-wide via SharePoint admin center → Policies → Sharing → set OneDrive to 'Only people in your organization', then Save.
