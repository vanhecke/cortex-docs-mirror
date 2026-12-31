# Idle timeout
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000754
FType: Idle timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-timeout-cisco-meraki-organization-adc60fc8-2f51-47f9-9a83-7137a182e55d

## Description

The setting allows configuring accounts to be locked out after the specified number of consecutive failed login attempts. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Choose an organization. Hover on 'Organization' from the left side panel. Click on 'Settings' under 'CONFIGURE'. Navigate to the 'Security' section. Select the 'Idle timeout' checkbox. Enter the suggested value for 'Idle timeout' in the textbox. Click on the 'Save' button from the pop-up window at the bottom right corner.
