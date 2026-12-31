# AWS IAM deprecated managed policies in use by User
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_USER_MANAGED_POLICY
Clouds: AWS
FID: 60000207
FType: AWS IAM deprecated managed policies in use by User
GenFinding: yes
Tactic: TA0003 (TA0003)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-deprecated-managed-policies-in-use-by-user

## Description

AWS IAM users employing deprecated managed policies represent a significant security risk. Using outdated policies exposes systems to potential exploits due to missing security updates and unpatched vulnerabilities present in the deprecated policies. The AWS IAM service manages user and role permissions. Deprecated managed policies lack the enhanced security controls and access restrictions of their replacements. Continuing to use them leaves systems vulnerable to unauthorized access, data breaches, and privilege escalation, potentially leading to a compromised environment. The impact of this misconfiguration could be substantial, ranging from data loss and service disruption to full account compromise. Utilizing updated policies ensures alignment with current security best practices, minimizing the attack surface and mitigating potential risks. This approach strengthens the overall security posture of the environment. To remediate this, immediately replace all instances of deprecated managed policies like AmazonElasticTranscoderFullAccess with their updated equivalents, such as AmazonElasticTranscoder_FullAccess. Thoroughly review the differences between old and new policies before migrating. If specific permissions are required that have been removed, add them individually to the updated policy, ensuring adherence to the principle of least privilege.

## Remediation

Manual steps: AWS IAM User Managed Policy - Manual remediation steps: Go to the AWS console IAM dashboard. Click Policies on the left navigation menu. Enter the deprecated IAM policy name into the filter. Click on the policy name. Select the Policy usage tab. Check all attached users, make note of them, then select Detach. Click Policies on the left navigation menu. Enter the new IAM policy name into the filter. Click on the policy name. Select the Policy usage tab. Select Attach and check all the users you made a note of. Click Attach policy.
