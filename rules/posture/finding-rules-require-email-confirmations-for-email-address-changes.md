# Require email confirmations for email address changes

ID: posture/finding-rules-require-email-confirmations-for-email-address-changes
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If Require email confirmations for email address changes is enabled (true), when users change their email address, they receive an email at the new address with a link. After they click the link, their new email address takes effect. For orgs created before Winter ‘20, the field isn't enabled by default. For new orgs, this field is always enabled. To disable the field (not recommended), contact Salesforce Customer Support. Available in API version 47.0 and later. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Identity Verification' in the quick find box. Set the suggested value for the 'Require email confirmations for email address changes' check box. Click 'save' at the bottom of the page.
