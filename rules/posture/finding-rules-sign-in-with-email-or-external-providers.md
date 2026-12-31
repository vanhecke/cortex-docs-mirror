# Sign-in with email or external providers
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT
FID: 160000876
FType: Sign-in with email or external providers is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sign-in-with-email-or-external-providers

## Description

Select one or more methods that users can choose to log in: One-time passcode: Users will receive codes via email that can be used to sign in to Databricks. Google Sign-in: Users can sign in to Databricks with their existing Google accounts. Microsoft Entra ID: Users can sign in to Databricks with their existing Microsoft Entra ID accounts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to Databricks Administration. In the sidebar, click on Security. Click the Authentication tab. Next to Authentication, click Manage. Choose Sign-in with email or external providers. In Choose sign-in options, select one or more methods that users can choose to log in: One-time passcode: Users will receive codes via email that can be used to sign in to Databricks. Google Sign-in: Users can sign in to Databricks with their existing Google accounts. Microsoft Entra ID: Users can sign in to Databricks with their existing Microsoft Entra ID accounts.
