# Minimize One-Time Out of Band Verifier Lifetime Duration

ID: posture/finding-rules-minimize-one-time-out-of-band-verifier-lifetime-duration
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The duration, in minutes, for which the one-time code sent to the user's email address remains valid. Recommended Value: At most [ 10 ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.multifactor.onetime.code.validity'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
