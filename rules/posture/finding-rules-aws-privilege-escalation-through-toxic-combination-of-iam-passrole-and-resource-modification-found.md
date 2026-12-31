# AWS Privilege Escalation Through Toxic Combination of iam:PassRole and Resource Modification found
Sev: Low
Type: Finding
Cat: IDENTITY
Module: CIEM
Assets: AWS_GLUE_JOB; EC2_INSTANCE
Clouds: AWS
FID: 40000044
FType: AWS Privilege Escalation Through Toxic Combination of iam:PassRole and Resource Modification found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/aws-privilege-escalation-through-toxic-combination-of-iam-passrole-and-resource-modification-found

## Description

This entity had permissions to perform a combination of actions resulting in privilege escalation through the use of iam:PassRole and the modification of a resource
