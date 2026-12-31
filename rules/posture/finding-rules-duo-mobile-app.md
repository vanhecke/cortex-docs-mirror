# Duo Mobile app
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000836
FType: Duo Mobile app is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/duo-mobile-app

## Description

Enables or disables the Duo Mobile app as a valid authentication method. Also controls features like biometric prompts or Duo Restore. Recommended Value: Should be equal to [ 3.8.0 ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Duo Mobile app section within the policy settings. Enable Encourage users to update and set it to prompt users immediately when their app version is out of date or reaches end of life. Enable Block versions to block users immediately if their Duo Mobile app is out of date or unsupported. Specify to block any versions less than 3.8.0 to prevent access from outdated Duo Mobile versions. Confirm that this policy applies to Android and iOS devices only. Click Save to apply the changes.
