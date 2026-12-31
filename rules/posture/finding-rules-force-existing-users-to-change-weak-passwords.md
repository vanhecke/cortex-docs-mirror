# Force Existing Users To Change Weak Passwords
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002057
FType: Force Existing Users To Change Weak Passwords is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/force-existing-users-to-change-weak-passwords

## Description

The setting Forces existing users to change weak passwords to make existing users upgrade password strength to meet the specified requirements. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Login Settings' section, select checkbox as per suggestion for 'Force Existing Users To Change Weak Passwords'. Navigate to the bottom of the page and click on 'Save' button to update the setting.
