# Administrator User Access Key Bypasses MFA

ID: posture/detection-rules-administrator-user-access-key-bypasses-mfa
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies administrator users with MFA enabled who have active access keys. Access keys provide programmatic access that completely bypasses Multi-Factor Authentication, allowing anyone with the key to authenticate as the user without an additional verification step. Since the user has administrative permissions, a compromised access key could grant an adversary full administrative control over the environment, rendering the MFA protection ineffective.

## Response

AWS: AWS IAM Access Key - Deactivate and delete the access key AWS IAM Service Specific Credential - Deactivate and delete the service-specific credential
