# Lock sessions to the domain in which they were first used

ID: posture/finding-rules-lock-sessions-to-the-domain-in-which-they-were-first-used
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Associates a current UI session for a user, such as a community user, with a specific domain. The setting helps prevent unauthorized use of the session ID in another domain. This setting is enabled by default for orgs created with the Spring '15 release or later. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Session Settings' section set the suggested value for the 'Lock sessions to the domain in which they were first used' check box. Click 'save' at the bottom of the page.
