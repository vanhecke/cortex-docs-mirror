# AWS KMS Key policy overly permissive
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_KMS_KEY_ROTATION_STATUS
Clouds: AWS
FID: 60000521
FType: AWS KMS Key policy overly permissive
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-kms-key-policy-overly-permissive

## Description

Overly permissive AWS KMS key policies enable unauthorized access to sensitive data encrypted with those keys. These policies grant excessive permissions, potentially allowing malicious actors to decrypt data, modify key settings, or even delete keys entirely. AWS KMS keys control access to encrypted data. A misconfigured key policy, granting permissions beyond what's necessary creates a significant security risk. Attackers exploiting this misconfiguration could gain unauthorized access to encrypted data, potentially leading to data breaches or operational disruptions. The impact of this misconfiguration includes data breaches, unauthorized access to sensitive information, and disruption of services dependent on encrypted data. Following the principle of least privilege ensures that only authorized users and services with the necessary permissions can access the KMS key, minimizing the impact of potential compromises. Implement least privilege by granting only the minimum necessary permissions in your KMS key policies. Regularly review and audit key policies to identify and remove unnecessary permissions. Use AWS Identity and Access Management (IAM) roles and policies to control access to KMS keys, rather than relying solely on overly permissive key policies.

## Remediation

Log in to the AWS console In the console, select the specific region from region drop-down on the top right corner, for which the alert is generated Navigate to Key Management Service (KMS) Click on 'Customer managed keys' (Left Panel) Select reported KMS Customer managed key Click on the 'Key policy' tab Click on 'Edit', Replace the 'Everyone' grantee (i.e. '*') from the Principal element value with an AWS account ID or an AWS account ARN. OR Add a Condition clause to the existing policy statement so that the KMS key is restricted. Click on 'Save Changes'
