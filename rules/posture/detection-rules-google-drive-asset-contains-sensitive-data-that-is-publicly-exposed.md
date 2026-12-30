# Google Drive Asset Contains Sensitive Data that is Publicly Exposed

ID: posture/detection-rules-google-drive-asset-contains-sensitive-data-that-is-publicly-exposed
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Google Drive files that are publicly accessible and contain sensitive data. Public sharing of files containing sensitive information increases the risk of unauthorized access, data breaches, and compliance violations. Organizations should enforce strict sharing policies to limit access to verified users only and prevent public exposure of sensitive content.

## Response

Remediation Instructions: Navigate to Google Drive at https://drive.google.com and sign in with the appropriate account. Locate the file that has been identified as publicly accessible. Right-click on the file and select 'Share', or click the 'Share' button after selecting the file. In the sharing settings, under 'General access', change the access from 'Anyone with the link' to 'Restricted'. Click 'Done' to apply the changes. The file will no longer be publicly accessible. Alternatively, to restrict sharing at the organization level: Sign in to the Google Workspace Admin Console at https://admin.google.com. Navigate to Apps → Google Workspace → Drive and Docs. Click on 'Sharing settings'. Under 'Sharing outside of your organization', select 'Off' or restrict to 'Allowlisted domains' to prevent public sharing. Under 'Link sharing default', set the default to 'Restricted' to prevent new files from being shared publicly by default. Click 'Save' to apply the organization-wide policy changes. To remove sensitive data: Navigate to Google Drive and locate the file. Review the contents of the file and identify any sensitive data. Delete or redact the sensitive data from the file. If the file is no longer needed, move it to Trash and empty the trash to permanently delete it.
