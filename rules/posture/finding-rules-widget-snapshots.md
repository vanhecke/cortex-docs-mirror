# Widget Snapshots
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000239
FType: Widget Snapshots is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/widget-snapshots

## Description

Widget Snapshots allow users to share URLs that link directly to a widget and display a static image of its graph. This capability can be useful for sharing and collaboration within third-party tools. The static image is public, enabling third-party apps to render a preview of the graph. However, viewing the actual widget with live data requires a Datadog account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Click on Public Sharing. In the Settings Tab > Widget Snapshots > Enable. You will receive a prompt click enable.
