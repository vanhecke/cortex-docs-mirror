# Resource based policy tampering risk due to a publicly exposed and vulnerable EC2 instance with risky resource based policy altering permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001132
FType: Resource based policy tampering risk due to a publicly exposed and vulnerable EC2 instance with risky resource based policy altering permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/resource-based-policy-tampering-risk-due-to-a-publicly-exposed-and-vulnerable-ec2-instance-with

## Description

Publicly exposed and vulnerable EC2 instances with permissions to alter resource-based policies pose a significant security risk, enabling attackers to compromise the instance and modify resource access controls. Attackers could exploit this attack path by leveraging the publicly exposed vulnerability to gain initial access to the EC2 instance. With 'ecr:SetRepositoryPolicy','serverlessrepo:PutApplicationPolicy','backup:PutBackupVaultAccessPolicy','efs:PutFileSystemPolicy','glacier:SetVaultAccessPolicy','secretsmanager:PutResourcePolicy','events:PutPermission','mediastore:PutContainerPolicy','glue:PutResourcePolicy','ses:PutIdentityPolicy','lambda:AddPermission','lambdaAddLayerVersionPermission','s3:PutBucketPolicy','s3:PutBucketAcl','s3:PutObject','s3:PutObjctAcl','kms:CreateGrant','kms:PutKeyPolicy','es:UpdateElasticsearchDomainConfig','sns:AddPermission','sqs:AddPermission' permissions, they could then modify resource policies, potentially exposing sensitive data or granting unauthorized access to other AWS resources. This compromises data confidentiality and integrity, and disrupts service availability. Mitigate this risk by immediately patching the identified vulnerabilities on the EC2 instance. Restricting network access to the EC2 instance, through security groups and network ACLs, is crucial to prevent unauthorized external access. Regularly review and minimize permissions granted to the EC2 instance, adhering to the principle of least privilege. To break the attack chain, immediately revoke unnecessary permissions. Implement strong network security controls, including security groups and network ACLs, to limit external access. Regularly scan for vulnerabilities and promptly apply patches. Employ a robust vulnerability management program.

## Remediation

[shared B0253]
