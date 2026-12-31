# Enable SMS Code Notification for Enrollment and Verification
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001924
FType: SMS Code Notification for Enrollment and Verification is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-sms-code-notification-for-enrollment-and-verification

## Description

This property "password_reset.sms.use_notify" controls usage SMS code notification for enrollment and verification. If "password_reset.sms.use_notify" is set to the recommended value "true", then user will be notifed for password reset for SMS verification method and new device enrollment. Using SMS code notification for enrollment and verification is more secure that default email notification. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'password_reset.sms.use_notify'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
