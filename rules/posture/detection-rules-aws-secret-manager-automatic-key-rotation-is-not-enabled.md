# AWS Secret Manager Automatic Key Rotation is not enabled

ID: posture/detection-rules-aws-secret-manager-automatic-key-rotation-is-not-enabled
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Secrets Manager secrets without automatic key rotation are vulnerable to compromise. Failure to rotate secrets regularly leaves them susceptible to exploitation if a secret is leaked or compromised. AWS Secrets Manager provides the ability to automatically rotate secrets. Disabling this feature increases the risk of data breaches. Attackers could exploit compromised secrets to gain unauthorized access to sensitive information, leading to data exfiltration, service disruption, or account takeover. The impact of this misconfiguration is significant. Compromised secrets can lead to complete system compromise, potentially resulting in substantial financial loss, reputational damage, and regulatory fines. Regular key rotation minimizes the impact of compromised credentials by limiting the window of vulnerability. Enable automatic key rotation for all AWS Secrets Manager secrets. Regularly review and update rotation schedules to align with organizational security policies. Ensure secrets are stored securely and access is strictly controlled. NOTE: This policy does not include secret manager which are managed by some of the AWS services that store AWS Secrets Manager secrets on your behalf. Refer: https://docs.aws.amazon.com/secretsmanager/latest/userguide/service-linked-secrets.html

## Response

To enable Automatic Key Rotation for AWS Secret Manager follow the steps mentioned in below URL: https://aws.amazon.com/blogs/security/how-to-configure-rotation-windows-for-secrets-stored-in-aws-secrets-manager/#:~:text=Use%20Case%203
