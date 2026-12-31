# Enable Sender ID compliance
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000139
FType: Sender ID compliance is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-sender-id-compliance

## Description

To have receiving mail servers use the Sender ID email authentication protocol to verify the sender. This setting also populates the Sender field in the envelope of every email you send from Salesforce with no-reply@salesforce.com. If you enable this option, the recipient's email client may append the phrase “Sent on behalf of” to the “From:” field of emails received from Salesforce. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Deliverability' in the quick find box. Set the suggested value for the 'Enable Sender ID compliance' check box. Click 'save' at the top of the page.
