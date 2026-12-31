# Limit max subscriptions per user per day
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001891
FType: Limit max subscriptions per user per day is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/limit-max-subscriptions-per-user-per-day

## Description

The maximum number of Social Q&A questions to which a user can subscribe to in a day. If no value is defined, then no restrictions are applied on the number of subscriptions that the user can initiate. Recommended Value: At most [ 500 ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'sn_kb_social_qa.max_subscriptions_per_user_daily'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
