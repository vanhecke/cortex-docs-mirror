# Key Management

ID: posture/finding-rules-key-management
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A private key signs the JSON Web Token, and a public key validates it on the customer side. This means that apps have access to authentication, either by having none at all, or limiting the number of services with private key access. Recommended Value: Should be equal to [ 0 ]

## Response

Remediation Instructions: In the Admin Console, go to Workflow. Click on "Key Management". Click on "Create New Key".
