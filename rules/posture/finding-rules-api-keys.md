# API keys

ID: posture/finding-rules-api-keys
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Application keys, in conjunction with your organization’s API key, give users access to Datadog’s programmatic API. Application keys are associated with the user account that created them and by default have the permissions and scopes of the user who created them. Recommended Value: Less than [ 5 ]

## Response

Remediation Instructions: Navigate to Organization settings, then click the API keys or Client Tokens tab. Click the New Key or New Client Token button, depending on which you’re creating. Enter a name for your key or token. Click Create API key or Create Client Token.
