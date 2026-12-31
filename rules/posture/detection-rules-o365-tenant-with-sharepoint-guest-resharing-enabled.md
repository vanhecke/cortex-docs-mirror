# O365 Tenant with SharePoint Guest Resharing Enabled
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: MICROSOFT_365_TENANT
Clouds: AZURE
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/o365-tenant-with-sharepoint-guest-resharing-enabled

## Description

This rule detects Office 365 tenants where SharePoint guest resharing is enabled. Allowing external users to re-share content can result in data leakage, unauthorized access, and diminished control over information flow. Disabling guest resharing is a key step in maintaining data security and compliance in collaborative environments.

## Remediation

Manual steps: Microsoft 365 Tenant - Disable guest resharing in SharePoint Online: Go to the Microsoft 365 admin center and sign in with admin credentials. In the left navigation, expand Admin centers and select SharePoint. In the SharePoint admin center, select Policies → Sharing. Scroll down to the More external sharing settings section. Uncheck the option Allow guests to share items they don’t own. Click Save to apply the changes.
