# SMS batch size
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000802
FType: SMS batch size is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sms-batch-size

## Description

The number of passcodes to be sent in each text message. The additional passcodes can be stored for later authentications (when traveling, etc.). You may specify up to 10 passcodes. The Universal Prompt will always send one passcode at a time. Recommended Value: Should be equal to [ 1 ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on SMS Passcodes. Go to SMS Batch Size. Set a minimum of 1 passcode.
