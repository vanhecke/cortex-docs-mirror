# Disable dashboard bundle caching

ID: posture/finding-rules-disable-dashboard-bundle-caching
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Caching now updates only the dashboard elements that have changed instead of a full refresh with every user interaction. This can cause data inconsistency issues with the apis. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: From Setup, in the Quick Find box, enter Analytics, and select Settings. Select Disable dashboard bundle caching
