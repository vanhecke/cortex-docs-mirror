# Block Rooted or Jailbroken Mobile Devices

ID: posture/finding-rules-block-rooted-or-jailbroken-mobile-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allow mobile users to access ServiceNow's mobile application when the mobile device is hacked (rooted Android or jailbroken iOS). Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.sg.allow_rooted_jailbroken_device'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
