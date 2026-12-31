# Verify Certificate Revocation
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001824
FType: Verify Certificate Revocation is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/verify-certificate-revocation

## Description

If "com.glide.communications.httpclient.verify_revoked_certificate" is not set to the recommended value of "true", then certificate revocation will not be checked during TLS handshake, bypassing an important security check. This is dangerous and risky because an attacker with a revoked certificate can simply neglect to provide a valid certificate and hence break the notion of PKI/digital certificate trust that is foundational to the web. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.communications.httpclient.verify_revoked_certificate'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
