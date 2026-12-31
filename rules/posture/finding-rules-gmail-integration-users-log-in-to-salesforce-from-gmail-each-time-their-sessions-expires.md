# Gmail integration users log in to Salesforce from Gmail each time their sessions expires.
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000140
FType: Gmail integration users log in to Salesforce from Gmail each time their sessions expires. is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/gmail-integration-users-log-in-to-salesforce-from-gmail-each-time-their-sessions-expires

## Description

Indicates whether Gmail integration users log into Salesforce from Gmail each time their sessions expires. If set to true, users log in from the Gmail integration once, and their credentials are remembered the next time they use the Gmail integration. If set to false, users log in to Salesforce from the Gmail integration each time their Salesforce session expires. The default value is false. This field can only be used if the enableGmailIntegration field is set to true. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Note: this setting will only appear if you have Gmail Integration enabled. From the Setup page search 'Gmail Integration and Sync' in the quick find box and go to it. Set the switch next to ' Keep Gmail and Salesforce Connected' to the suggested value.
