# Require Jamf Pro users to acknowledge edits

ID: posture/finding-rules-require-jamf-pro-users-to-acknowledge-edits
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Jamf Pro users will be prompted to type COMMIT in the criteria summary before saving. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Impact alert notifications and go to "Scopeable objects". Find a checkbox which says "Require Jamf Pro users to acknowledge edits". Choose the recommended value for this setting. [Enable]
