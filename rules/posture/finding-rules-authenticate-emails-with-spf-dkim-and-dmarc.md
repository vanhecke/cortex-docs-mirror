# Authenticate Emails with SPF, DKIM, and DMARC

ID: posture/finding-rules-authenticate-emails-with-spf-dkim-and-dmarc
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Rejects or suspends emails failing SPF, DKIM, or DMARC alignment checks. Prevents spoofed or suspicious messages from reaching your system. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. Navigate to Channels → Email. Scroll to 'Authenticate emails with SPF, DKIM, and DMARC'. Select 'Enhanced' mode to enforce alignment. Click Save and review suspended tickets regularly.
