# Access to app resources and sharing functions require use of passwords to ensure data protection
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE; FIGMA_ORGANIZATION; MICROSOFT_365_TENANT; MICROSOFT_TEAMS_TENANT; OKTA_INSTANCE; SALESFORCE_ORGANIZATION; SHAREFILE_ACCOUNT; SHOPIFY_INSTANCE; SYNCPLICITY_ORGANIZATION; WORKDAY_TENANT; WRIKE_ACCOUNT; ZOHO_WORKDRIVE_ORGANIZATION; ZOOM_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/access-to-app-resources-and-sharing-functions-require-use-of-passwords-to-ensure-data-protection

## Description

Allowing access to app resources or sharing capabilities of an app without a password opens up access to data to unauthorized users. To protect your critical data, enable password protection for access to resources and sharing functions.

## Remediation

Businessmap: Businessmap Instance - Please follow steps below to remediate violation for : Enforce password for public filters and reports Figma: Figma Organization - Please follow steps below to remediate violation for : Require passwords Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Remove share write permission set to ‘Everyone’ Microsoft Teams Tenant - Please follow steps below to remediate violation for : Box, Please follow steps below to remediate violation for : Citrix files, Please follow steps below to remediate violation for : DropBox, Please follow steps below to remediate violation for : Egnyte, Please follow steps below to remediate violation for : Google Drive Okta: Okta Instance - Please follow steps below to remediate violation for : Skip the verify screen and redirect to the IdP authenticator Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Enable Sharing Inheritance, Please follow steps below to remediate violation for : Disallow users to access Data Manager (Legacy) ShareFile: Sharefile Account - Please follow steps below to remediate violation for : Type of Passcode Shopify: Shopify Instance - Please follow steps below to remediate violation for : Password Protection On the Online Store Syncplicity: Syncplicity Organization - Please follow steps below to remediate violation for : Shared Links Password Protection Policy Workday: Workday Tenant - Please follow steps below to remediate violation for : Display Task Step Attachments on Subprocesses, Please follow steps below to remediate violation for : Remove documents awaiting eSignature when Document is Canceled Wrike: Wrike Account - Please follow steps below to remediate violation for : Password protection is mandatory for guest Zoho Workdrive: Zoho Workdrive Organization - Please follow steps below to remediate violation for : Enforce passwords for external share links Zoom: Zoom Account - Please follow steps below to remediate violation for : Allow chat members to send and receive files in chats and channels, Please follow steps below to remediate violation for : Who can send and receive files in chats and channels, Please follow steps below to remediate violation for : Allow API token to integrate with a 3rd-party device to provide closed captioning
