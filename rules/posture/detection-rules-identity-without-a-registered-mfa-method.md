# Identity Without a Registered MFA Method

ID: posture/detection-rules-identity-without-a-registered-mfa-method
Severity: Low
Type: Detection
MITRE: T1110 (T1110) (T1110), T1110.001 (T1110.001) (T1110.001)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies an identity that has no MFA method registered. MFA protects against password-based attacks. Without MFA, the identity is at risk of takeover, which can compromise the entire organization.

## Response

Manual steps: Aha.io User, Anthropic User, Apollo User +47 more - Enforce MFA registration for the identity in the management console of the SaaS provider that owns it: Sign in to the management console of the identity provider that owns {entity}. Use the built-in MFA enrollment tools to require all identities to register an MFA method. Make sure to exclude emergency access accounts. Limit the snooze or skip period so identities cannot postpone the enrollment for a long time. Verify that {entity} has registered at least one MFA method.
