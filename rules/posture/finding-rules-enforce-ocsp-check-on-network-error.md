# Enforce OCSP Check on Network Error
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001912
FType: OCSP Check on Network Error is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-ocsp-check-on-network-error

## Description

If "com.glide.communications.httpclient.ocsp_allow_network_error" is not set to the recommended value of "false", and the OCSP check is encountering a network error (e.g. a timeout or problem fetching the revocation information, etc.) it will bypass the OSCP security check and consider it successful. This is dangerous and risky because an attacker with a revoked certificate can simply neglect to provide an OCSP response when a browser connects to it and the browser will mistakenly accept their revoked certificate, breaking the notion of PKI/digital certificate trust that is foundational to the web. Use of revoked certificates is often an indicator of malicious activity unless servers are out of sync. Recommended Value: Should be equal to [ FALSE ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.communications.httpclient.ocsp_allow_network_error'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
