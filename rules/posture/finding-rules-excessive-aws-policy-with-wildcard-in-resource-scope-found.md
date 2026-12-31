# Excessive AWS policy with wildcard in resource scope found
Sev: Low
Type: Finding
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_GROUP; AWS_IAM_POLICY; AWS_IAM_ROLE; AWS_IAM_USER
Clouds: AWS
FID: 40000039
FType: Excessive AWS policy with wildcard in resource scope found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/excessive-aws-policy-with-wildcard-in-resource-scope-found

## Description

A wildcard was identified in a resource scope within this policy, allowing actions on a wide range of resources
