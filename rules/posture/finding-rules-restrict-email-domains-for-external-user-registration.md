# Restrict Email Domains for External User Registration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001830
FType: Email Domains for External User Registration is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-email-domains-for-external-user-registration

## Description

If "sn_ext_usr_reg.allowed_email_domains" is not set with a whitelist of acceptable domains, then malicious actors could perform registration using emails addresses from unwanted domains. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'sn_ext_usr_reg.allowed_email_domains'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
