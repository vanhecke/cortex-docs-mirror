# AWS IAM SSH keys for AWS CodeCommit have aged more than 90 days without being rotated
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_SSH_PUBLIC_KEYS
Clouds: AWS
FID: 60000182
FType: AWS IAM SSH keys for AWS CodeCommit have aged more than 90 days without being rotated
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-ssh-keys-for-aws-codecommit-have-aged-more-than-90-days-without-being-rotated

## Description

AWS Identity and Access Management (IAM) SSH keys associated with AWS CodeCommit repositories that have not been rotated within the past 90 days represent a significant security risk. These keys provide access to sensitive code and repository data. AWS CodeCommit utilizes IAM for authentication, and SSH keys are a common access method. Unrotated keys allow attackers who compromise an older key to maintain unauthorized access to the repositories, potentially leading to data breaches, intellectual property theft, or malicious code injection. Failing to rotate these keys increases the window of opportunity for exploitation. The impact of this misconfiguration could be substantial, resulting in data loss, reputational damage, regulatory fines, and business disruption. Regular key rotation is a crucial security best practice, as it minimizes the impact of any compromised key. By limiting the effective lifespan of any single key, the potential damage from a breach is greatly reduced. To mitigate this risk, implement automated key rotation for all IAM SSH keys associated with AWS CodeCommit. Establish a policy mandating rotation at least every 90 days, or more frequently depending on the sensitivity of the code. Utilize AWS's IAM features and tools to manage key rotation, ensuring proper logging and monitoring of these activities. Regularly review and audit access keys to identify and rotate any that are not actively in use.

## Remediation

Manual steps: AWS IAM SSH Public Keys - Manual remediation steps: Login to AWS Console Goto IAM and select Users Choose the reported user Goto Security Credential Delete the SSH Key ID and upload a new SSH Key Key creation steps: https://docs.aws.amazon.com/codecommit/latest/userguide/setting-up-ssh-unixes.html
