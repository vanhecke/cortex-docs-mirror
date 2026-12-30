# Require Captcha for Guest Walk-up Experience in Customer Service Application

ID: posture/finding-rules-require-captcha-for-guest-walk-up-experience-in-customer-service-application
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Require Captcha for Guest Walk-up Experience in Customer Service Application. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'sn_guest_walkup_cs.captcha.enabled'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
