# Excessive AWS policy with full wildcard in action found
Sev: Low
Type: Finding
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_GROUP; AWS_IAM_POLICY; AWS_IAM_ROLE; AWS_IAM_USER
Clouds: AWS
FID: 40000006
FType: Excessive AWS policy with full wildcard in action found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/excessive-aws-policy-with-full-wildcard-in-action-found

## Description

A full wildcard was identified in an action within this policy
