# AWS Cognito identity pool allows unauthenticated guest access

ID: posture/detection-rules-aws-cognito-identity-pool-allows-unauthenticated-guest-access
Severity: Medium
Type: Detection
MITRE: T1078 (T1078) (T1078)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unauthenticated guest access in AWS Cognito identity pools enables unauthorized users to assume roles within your AWS account, potentially leading to data breaches and account compromise. AWS Cognito identity pools manage user authentication and authorization. Allowing unauthenticated guest access bypasses security controls, granting these users the permissions associated with the assumed role. Attackers could exploit this misconfiguration to access sensitive data or perform malicious actions without proper authentication. The impact of this misconfiguration could range from data exfiltration to full account takeover. Restricting unauthenticated access ensures that only authenticated and authorized users can access your AWS resources, thereby reducing the risk of unauthorized activity. Implementing strong authentication mechanisms is crucial for maintaining data integrity and security. To mitigate this risk, disable unauthenticated guest access in all AWS Cognito identity pools. Implement robust authentication methods such as multi-factor authentication (MFA) and regularly review and restrict the permissions granted to assumed roles to the principle of least privilege.

## Response

Manual steps: Amazon Cognito Identity Pool - Manual remediation steps: To deactivate guest access in an identity pool, Log in to AWS console Navigate to the reported resource region by selecting the region from the dropdown in the top right corner. Navigate to the Amazon Cognito dashboard Under 'Identity pools' section, select the reported identity pool In 'User access' tab, under 'Guest access' section Click on 'Deactivate' button to deactivate the guest access configured. NOTE: Before you deactivate unauthenticated guest access, it is must to have at-least one authenticated access configured in your identity pool.
