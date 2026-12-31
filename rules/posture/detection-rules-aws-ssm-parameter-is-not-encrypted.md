# AWS SSM Parameter is not encrypted
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_SSM_PARAMETER
Clouds: AWS
FID: 60000264
FType: AWS SSM Parameter is not encrypted
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ssm-parameter-is-not-encrypted

## Description

Unencrypted AWS Systems Manager (SSM) parameters expose sensitive data like passwords and database credentials, increasing the risk of data breaches and unauthorized access. SSM parameters containing sensitive information should always be encrypted at rest to protect against potential compromises. AWS Systems Manager allows storing parameters as secure strings, which are encrypted. Failure to encrypt sensitive parameters stored within SSM leaves them vulnerable to unauthorized access if the AWS account is compromised or if an attacker gains access to the underlying infrastructure. This could lead to data exfiltration, service disruption, or complete account takeover. A misconfiguration resulting in unencrypted parameters significantly increases the risk of data breaches, impacting confidentiality and potentially leading to regulatory non-compliance. Encrypting sensitive data at rest is a critical security best practice to mitigate data breaches and maintain compliance with industry standards and regulations. To remediate this, ensure all SSM parameters containing sensitive information are configured with encryption. Regularly review and update the encryption settings for existing parameters. Implement strong access controls to limit who can access and modify these parameters.

## Remediation

Manual steps: AWS SSM Parameter - Manual remediation steps: Sign in to the AWS Console Go to System Manager In the navigation panel, Click on 'Parameter Store' Choose the reported parameter and port it to a new parameter with Type 'SecureString' Delete the reported parameter by clicking on 'Delete' Click on 'Delete parameters'
