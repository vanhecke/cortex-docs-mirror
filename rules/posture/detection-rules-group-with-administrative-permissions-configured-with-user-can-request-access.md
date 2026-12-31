# Group with Administrative Permissions Configured with 'User Can Request Access'
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: OCI_IAM_GROUP
Clouds: OCI
GenFinding: no
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/group-with-administrative-permissions-configured-with-user-can-request-access

## Description

Identifies OCI IAM groups that have administrative permissions and are configured to allow users to request access (self-join). This toxic combination means any user in the OCI tenancy can request to join a group that grants admin-level permissions, creating a privilege escalation path.

## Remediation

OCI: OCI IAM Group - Disable 'User Can Request Access' on the OCI IAM Group
