# AWS Secrets Manager secret configured with automatic rotation not rotated as scheduled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_SECRETS_MANAGER_SECRET
Clouds: AWS
FID: 60000988
FType: AWS Secrets Manager secret configured with automatic rotation not rotated as scheduled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-secrets-manager-secret-configured-with-automatic-rotation-not-rotated-as-scheduled

## Description

AWS Secrets Manager secrets failing scheduled rotation pose a significant security risk. Secrets not rotated as planned leave organizations vulnerable to compromise if those secrets are obtained by malicious actors. The AWS Secrets Manager service allows for automated rotation of secrets, a crucial security best practice. However, misconfiguration or failures in the rotation process can leave old secrets exposed for extended periods. Attackers could exploit these persistent secrets to gain unauthorized access to sensitive data and systems, leading to data breaches or complete system compromise. Failure to rotate secrets results in prolonged exposure of sensitive information, increasing the likelihood of successful attacks. Maintaining a robust secret rotation schedule is paramount to minimizing the window of opportunity for attackers. Regular rotation significantly reduces the impact of a potential compromise. To mitigate this risk, implement thorough monitoring of secret rotation schedules. Ensure that appropriate alerts are configured to notify security teams immediately if a rotation fails. Regularly review the rotation logs and configurations to identify and rectify any issues promptly. Implement robust logging and monitoring to detect and respond to any anomalies.

## Remediation

For help diagnosing and fixing common errors related to secrets rotation, refer to the URL: https://docs.aws.amazon.com/secretsmanager/latest/userguide/troubleshoot_rotation.html
