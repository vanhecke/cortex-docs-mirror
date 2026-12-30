# Allowed Domains For Mail Server

ID: posture/finding-rules-allowed-domains-for-mail-server
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting restricts the email domains to which alert emails can be sent. 'Note': Leave the field blank for no domain restriction. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the 'Server Settings' under the 'System' section. Click on the 'Email Settings'. Enter domains for the 'Allowed Domain' text box under the 'Email Domain' section. Navigate to the bottom of the page and click on the 'Save' button.
