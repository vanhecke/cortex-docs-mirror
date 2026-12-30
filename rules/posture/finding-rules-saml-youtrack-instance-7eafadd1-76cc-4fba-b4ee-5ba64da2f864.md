# SAML

ID: posture/finding-rules-saml-youtrack-instance-7eafadd1-76cc-4fba-b4ee-5ba64da2f864
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows enforcement of SAML SSO so that all organization members must authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Access Management'. Click on 'Auth modules'. Select 'SAML' from Auth modules list. Add SAML details and click on the suggested value.
