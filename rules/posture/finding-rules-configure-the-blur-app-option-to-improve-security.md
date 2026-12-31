# Configure the blur app option to improve security
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001806
FType: Blur app option to improve security is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/configure-the-blur-app-option-to-improve-security

## Description

As a security feature, administrators can configure the mobile app to blur when not in focus on a mobile device. When you double-click the home button on your mobile device to close apps or navigate back to where you left off, the ServiceNow app appears blurred. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.ui.sg.blur_ui_when_backgrounded'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
