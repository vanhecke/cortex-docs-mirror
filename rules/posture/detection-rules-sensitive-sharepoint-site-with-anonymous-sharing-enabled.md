# Sensitive SharePoint Site with Anonymous Sharing Enabled
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: MICROSOFT_SHAREPOINT_SITE
Clouds: AZURE
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-sharepoint-site-with-anonymous-sharing-enabled

## Description

This rule detects SharePoint sites configured with anonymous (unauthenticated) sharing. Allowing anyone with a link to access data bypasses access controls, exposing sensitive content to the public and increasing the risk of data leaks and compliance violations. Organizations should enforce strict sharing policies to limit access to verified users only.

## Remediation

Manual steps: Microsoft SharePoint Site - Disable anonymous sharing for the specific SharePoint site: Go to the SharePoint admin center at https://admin.microsoft.com and sign in with administrator credentials. In the left navigation panel, click on Sites → Active sites. Search for and select the SharePoint site {entity}. In the site settings pane, click on Policies → Sharing. In the External sharing settings, move the slider to New and existing guests or Only people in your organization to disable anonymous sharing. Click Save to apply the changes. Microsoft SharePoint Site - Remove Sensitive Data from SharePoint Document Library: Navigate to the SharePoint admin center or directly to the site URL {entity} using an account with site collection administrator permissions. Go to the Documents or appropriate document library associated with the site. Review the files in the document library and identify any that contain sensitive information. Use the Evidence section of this issue in Cortex to help locate flagged content. Select the sensitive files and choose either Delete or Download and sanitize them locally before uploading a cleaned version. Empty the Recycle Bin and Second-stage Recycle Bin to ensure complete removal, if required by policy.
