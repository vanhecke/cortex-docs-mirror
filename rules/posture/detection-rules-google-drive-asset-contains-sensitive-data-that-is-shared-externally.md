# Google Drive Asset Contains Sensitive Data that is Shared Externally
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: GOOGLE_PERSONAL_DRIVE; GOOGLE_SHARED_DRIVE
Clouds: GOOGLE_WORKSPACE
FID: 80000034
FType: Asset contains a File that is shared with External User
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/google-drive-asset-contains-sensitive-data-that-is-shared-externally

## Description

This rule detects Google Drive files that contain sensitive data and are shared with users external to the organization. Sharing sensitive files externally increases the risk of unauthorized access, data breaches, and compliance violations. Organizations should enforce strict sharing policies to limit access to internal users only and prevent external exposure of sensitive content.

## Remediation

Remediation Instructions: Navigate to Google Drive at https://drive.google.com and sign in with the appropriate account. Locate the file that has been identified as shared externally. Right-click on the file and select 'Share', or click the 'Share' button after selecting the file. Review the list of people with access. Identify and remove any external users (users outside your organization) by clicking the 'X' next to their name or changing their access to 'No access'. Under 'General access', ensure the access is set to 'Restricted' and not 'Anyone with the link' or 'Anyone in your organization with the link'. Click 'Done' to apply the changes. Alternatively, to restrict external sharing at the organization level: Sign in to the Google Workspace Admin Console at https://admin.google.com. Navigate to Apps → Google Workspace → Drive and Docs. Click on 'Sharing settings'. Under 'Sharing outside of your organization', select 'Off' or restrict to 'Allowlisted domains' to prevent external sharing. Optionally, enable 'Warn when files owned by users in your organization are shared outside of your organization' to alert users before sharing externally. Click 'Save' to apply the organization-wide policy changes. To remove sensitive data: Navigate to Google Drive and locate the file. Review the contents of the file and identify any sensitive data. Delete or redact the sensitive data from the file. If the file is no longer needed, move it to Trash and empty the trash to permanently delete it.
