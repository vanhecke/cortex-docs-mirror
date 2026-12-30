# OAuth 2.0 Access Token Enforcement using Mule OAuth Provider

ID: posture/finding-rules-oauth-2-0-access-token-enforcement-using-mule-oauth-provider
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

All calls to the API must include a client ID and client secret for an application that is registered to use the API. This policy will require updates to the RAML/OAS definition in order to function. You can obtain the RAML/OAS snippet. Recommended Value: Should be equal to [ Applied to all Environments ]

## Response

Remediation Instructions: Sign in to Anypoint Platform using an account that has the Organization Administrator permission. In the navigation bar or the main Anypoint Platform page, click API Manager. In API Manager, select Automated Policies from the left navigation menu. Click Apply new automated policy. Select the OAuth 2.0 Access Token Enforcement using Mule OAuth Provider policy that you want to configure as a provided policy. You can configure any included policies as an automated policy. Click Apply.
