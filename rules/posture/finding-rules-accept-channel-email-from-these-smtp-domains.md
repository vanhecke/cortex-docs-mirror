# Accept channel email from these SMTP domains

ID: posture/finding-rules-accept-channel-email-from-these-smtp-domains
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Used to limit the domain from which channels can receive emails. Recommended Value: Should not be equal to [ ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Teams settings". Scroll down to "Email integration" section and expand by clicking on it. Configure the domains in "Accept channel email from these SMTP domains" . Click on "Save".
