# Disable Legacy AngularJS Behavior
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001868
FType: Legacy AngularJS Behavior is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-legacy-angularjs-behavior

## Description

If "glide.angular.legacy" is not set to the recommended value of "false", then older prepatched angularJS versions are used. This could potentially lead to security risks arising from attacks on vulnerabilities discovered in outdated AngularJS library versions. This property was introduced for Quebec to patch angularJS security issues in versions 1.4 and 1.5.11. The system property is a failsafe in case any organizations depend on the non-patched versions of angularJS to run their custom implementations. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.angular.legacy'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
