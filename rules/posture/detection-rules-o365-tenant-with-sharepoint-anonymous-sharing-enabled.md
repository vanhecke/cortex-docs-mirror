# O365 Tenant with SharePoint Anonymous Sharing Enabled
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: MICROSOFT_365_TENANT
Clouds: AZURE
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/o365-tenant-with-sharepoint-anonymous-sharing-enabled

## Description

This rule detects Office 365 tenants where anonymous sharing is enabled across collaboration platforms such as SharePoint and OneDrive. Enabling link-based sharing without authentication increases the attack surface and introduces the risk of unmonitored access to sensitive or confidential content. Disabling anonymous sharing at the tenant level helps maintain strong data governance and reduces the risk of external data leaks.

## Remediation

Manual steps: Microsoft 365 Tenant - Disable anonymous sharing in SharePoint Online: Go to the Microsoft 365 admin center and sign in with global or SharePoint admin credentials. In the left-hand navigation pane, expand Admin centers and select SharePoint. In the SharePoint admin center, click on Policies → Sharing. Under the External sharing section, locate the SharePoint and OneDrive settings. Move the sharing slider to New and existing guests or Only people in your organization to disable anonymous (Anyone with the link) sharing. Click Save to apply the changes. Consider reviewing existing anonymously shared links using PowerShell or Microsoft Search to remove them if necessary.
