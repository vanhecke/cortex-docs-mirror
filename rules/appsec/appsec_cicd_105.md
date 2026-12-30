# User account credentials (access token and/or SSH Keys) are inactive in GitHub

ID: appsec/appsec_cicd_105
Severity: High
Tags: cortex-cloud, appsec

User account programmatic credentials including personal access tokens (PAT) and SSH keys authorized by SAML SSO, are inactive for more than 90 days. Although not in use, these credentials are still valid, enlarging the attack surface.

## Response

Minimize potential risks by deleting user account programmatic credentials that are not in use: Request the users to de-authorize or delete PATs and SSH Keys that are not in use Admins can delete credentials through the GitHub API
