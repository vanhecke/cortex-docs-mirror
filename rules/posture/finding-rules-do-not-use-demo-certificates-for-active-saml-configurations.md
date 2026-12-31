# Do Not Use Demo Certificates for Active SAML Configurations
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001881
FType: Do Not Use Demo Certificates for Active SAML Configurations is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/do-not-use-demo-certificates-for-active-saml-configurations

## Description

The demo certificates provided by ServiceNow should not be used in production SAML configurations. The certificates are common among all instances with known passphrase. If one of the SAML properties utilizing a certificate keystore is active ( require_signed_authnrequest, require_signed_logoutrequest or encrypt_assertion ) then the demo data must not be used. Since demo data is shared among all instance, there is no integrity garuntee of requests signed with shared certifcates. Any message encrypted by the IDP could be decrypted by any actor, if intercepted. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.authenticate.sso.saml2.keystore'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
