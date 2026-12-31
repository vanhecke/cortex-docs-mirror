# Limit Attachment Size in Training and Prediction Flows
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001897
FType: Limit Attachment Size in Training and Prediction Flows is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/limit-attachment-size-in-training-and-prediction-flows

## Description

This property "glide.platform_ml_di.max_attachment_size" dependent on plugin 'Platform Document Intelligence' controls the maximum allowed size limit for returning attachments in training or prediction flows. If "glide.platform_ml_di.max_attachment_size" is not set to the recommended value of 4000000 or less, then returning large files could cause a denial of service. Recommended Value: At most [ 4000000 ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.platform_ml_di.max_attachment_size'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
