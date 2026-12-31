# AWS CodeBuild project environment variables contain plaintext AWS credentials
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CODEBUILD_PROJECT
Clouds: AWS
FID: 60000944
FType: AWS CodeBuild project environment variables contain plaintext AWS credentials
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-codebuild-project-environment-variables-contain-plaintext-aws-credentials

## Description

AWS CodeBuild projects with environment variables storing AWS credentials ('AWS_ACCESS_KEY_ID', 'AWS_SECRET_ACCESS_KEY', 'Password') in plaintext represent a significant security risk. Storing these credentials directly exposes them to unauthorized access, potentially leading to a complete compromise of the AWS account. CodeBuild projects utilize environment variables for build configurations and sensitive data. Plaintext storage of credentials bypasses any security mechanisms, allowing anyone with access to the project's configuration to gain unauthorized access to AWS resources. This could enable attackers to perform malicious actions such as data exfiltration, resource modification, or deploying malware. A misconfiguration exposing these credentials could result in a complete breach of the AWS account and its associated resources. Storing sensitive credentials securely is crucial for maintaining confidentiality and integrity. This best practice prevents unauthorized access and maintains the security posture of the AWS environment. Implement secure credential management practices. Use AWS Secrets Manager or AWS Systems Manager Parameter Store to store and retrieve sensitive information like AWS credentials during the CodeBuild process. This ensures that credentials are not directly exposed in the environment variables, minimizing the risk of compromise.

## Remediation

Manual steps: AWS CodeBuild Project - Manual remediation steps: To remove environment variables from a AWS CodeBuild project, Log in to the AWS Management Console. In the console, select the specific region from the region drop-down in the top right corner, for which the alert is generated. Navigate to 'Developer Tools' from the 'Services' dropdown and select the 'CodeBuild'. In the navigation pane, choose 'Build projects'. Select the reported Build project and choose Edit, then click 'Environment' and Expand 'Additional configuration'. Choose 'Remove' next to the environment variables that contain plaintext credentials. When you have finished changing your CodeBuild environment configuration, click 'Update environment'. You can store environment variables with sensitive values in the AWS Systems Manager Parameter Store or AWS Secrets Manager and then retrieve them from your build spec according to your business requirements.
