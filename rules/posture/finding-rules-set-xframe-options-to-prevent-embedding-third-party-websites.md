# Set Xframe Options to Prevent Embedding Third-Party Websites
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001814
FType: Xframe Options to Prevent Embedding Third-Party Websites is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-xframe-options-to-prevent-embedding-third-party-websites

## Description

A string which contains the embedded VA and Live Agent X-Frame-Options header value for allowing iframe embeds of the chat. Recommended Value: Should be equal to [ sameorigin ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.cs.embed.xframe_options'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
