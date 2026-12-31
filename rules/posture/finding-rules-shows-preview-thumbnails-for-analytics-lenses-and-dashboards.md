# Shows preview thumbnails for Analytics lenses and dashboards.
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000141
FType: Shows preview thumbnails for Analytics lenses and dashboards. is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/shows-preview-thumbnails-for-analytics-lenses-and-dashboards

## Description

Shows preview thumbnails for all lenses and dashboards. A thumbnail can expose sensitive data to users who do not have access on the underlying dataset rows. If disabled, preview thumbnails do not show for lenses and dashboards based on datasets with security predicates. Indicates whether the thumbnail representations of Analytics lenses and dashboards are viewable (true) or not (false). Available in API version 47.0 and later. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From Setup, enter 'Reports and Dashboards Settings' in the quick find box and go to it. Set the suggested value for the 'Show preview thumbnails for Lightning reports and dashboards' check box. Click 'save'.
