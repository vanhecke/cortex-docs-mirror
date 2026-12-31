# Create an app discovery policy to identify new and trending cloud apps in your org
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000339
FType: Create an app discovery policy to identify new and trending cloud apps in your org is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/create-an-app-discovery-policy-to-identify-new-and-trending-cloud-apps-in-your-org

## Description

Establish an app discovery policy to identify and monitor new and popular cloud applications within the organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Defender for Cloud Apps portal, go to the App discovery policy page. Select the policy severity. Select filters according to your business requirements, then select the reports this policy will apply to. (Optional) Configure alerts settings such as email and text messages notifications. (Optional) Configure governance actions to tag apps.
