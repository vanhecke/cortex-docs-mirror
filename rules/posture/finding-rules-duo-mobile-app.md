# Duo Mobile app

ID: posture/finding-rules-duo-mobile-app
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enables or disables the Duo Mobile app as a valid authentication method. Also controls features like biometric prompts or Duo Restore. Recommended Value: Should be equal to [ 3.8.0 ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Duo Mobile app section within the policy settings. Enable Encourage users to update and set it to prompt users immediately when their app version is out of date or reaches end of life. Enable Block versions to block users immediately if their Duo Mobile app is out of date or unsupported. Specify to block any versions less than 3.8.0 to prevent access from outdated Duo Mobile versions. Confirm that this policy applies to Android and iOS devices only. Click Save to apply the changes.
