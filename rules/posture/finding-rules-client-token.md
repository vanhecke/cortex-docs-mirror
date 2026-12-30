# Client Token

ID: posture/finding-rules-client-token
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Client tokens are used to send events and logs from your user’s web and mobile applications. Deleting a client token that is linked to a RUM Application will cause your RUM Application to stop reporting. Recommended Value: Less than [ 5 ]

## Response

Remediation Instructions: Navigate to Organization settings, then click the API keys or Client Tokens tab. Click the New Key or New Client Token button, depending on which you’re creating. Enter a name for your key or token. Click Create API key or Create Client Token.
