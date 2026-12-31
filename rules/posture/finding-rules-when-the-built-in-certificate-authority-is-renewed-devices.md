# When the built-in certificate authority is renewed [Devices]
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000006
FType: When the built-in certificate authority is renewed [Devices] is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/when-the-built-in-certificate-authority-is-renewed-devices

## Description

Refers to how Jamf Pro handles the renewal of device identity certificates after the CA itself is renewed. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "MDM Profile settings" tab. Under 'MDM Profile Renewal for devices' go to "when the built-in certificate authority is renewed". Choose the recommended value for this setting. [Enable]
