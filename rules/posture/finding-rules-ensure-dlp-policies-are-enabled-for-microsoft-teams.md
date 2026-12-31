# Ensure DLP policies are enabled for Microsoft Teams
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000475
FType: DLP policies are enabled for Microsoft Teams is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-dlp-policies-are-enabled-for-microsoft-teams

## Description

Enable DLP (Data Loss Prevention) policies for Microsoft Teams to safeguard against data leaks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To enable DLP policies: Navigate to Microsoft Purview compliance portal https://compliance.microsoft.com. Under Solutions select Data loss prevention then Policies. Click Policies tab. Check Default policy for Teams then click Edit policy. The edit policy window will appear click Next At the Choose locations to apply the policy page, turn the status toggle to On for Teams chat and channel messages location and then click Next. On Customized advanced DLP rules page, ensure the Default Teams DLP policy rule Status is On and click Next. On the Policy mode page, select the radial for Turn it on right away and click Next. Review all the settings for the created policy on the Review your policy and create it page, and then click submit. Once the policy has been successfully submitted click Done. Default Value: Enabled (On). Note: To comply, the criteria is at least one configured policy.
