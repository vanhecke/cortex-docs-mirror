# Sign-in with email or external providers

ID: posture/finding-rules-sign-in-with-email-or-external-providers
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Select one or more methods that users can choose to log in: One-time passcode: Users will receive codes via email that can be used to sign in to Databricks. Google Sign-in: Users can sign in to Databricks with their existing Google accounts. Microsoft Entra ID: Users can sign in to Databricks with their existing Microsoft Entra ID accounts. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to Databricks Administration. In the sidebar, click on Security. Click the Authentication tab. Next to Authentication, click Manage. Choose Sign-in with email or external providers. In Choose sign-in options, select one or more methods that users can choose to log in: One-time passcode: Users will receive codes via email that can be used to sign in to Databricks. Google Sign-in: Users can sign in to Databricks with their existing Google accounts. Microsoft Entra ID: Users can sign in to Databricks with their existing Microsoft Entra ID accounts.
