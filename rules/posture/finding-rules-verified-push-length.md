# Verified Push Length

ID: posture/finding-rules-verified-push-length
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Number of digits required for verified push approval (default is 3). Recommended Value: Should be equal to [ 3 ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Navigate to Users > Administrators > Administrator Login Settings. Ensure Verified Duo Push is enabled. Locate the field labeled Verified Push Length. Enter the desired number of digits (e.g., 3 — the default and recommended value). Click Save to apply the setting.
