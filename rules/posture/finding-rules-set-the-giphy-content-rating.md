# Set the GIPHY content rating

ID: posture/finding-rules-set-the-giphy-content-rating
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set the GIPHY content rating. This feature is only available for Zoom Client v5.11.0 or later. Recommended Value: Should be equal to [ 2 ]

## Response

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under "Sharing," find "Allow users to use GIFs from GIPHY". Ensure this setting is enabled (toggled ON). If it's off, users won't be able to use GIPHY at all. Below the "Allow users to use GIFs from GIPHY" toggle, you'll find "Set GIPHY content rating". Use the dropdown menu to select the desired rating: G: This is the most restrictive rating, allowing only generally appropriate GIFs. PG: This allows GIFs with mild profanity, humor, or suggestive content. PG-13: This allows GIFs with moderate profanity, suggestive themes, or violence. R: This is the least restrictive rating, allowing GIFs with strong profanity, sexual content, or violence.
