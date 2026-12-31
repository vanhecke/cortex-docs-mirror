# IBM Cloud user with IAM policies provide administrative privileges for Activity Tracker Service
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_USER
Clouds: IBM_CLOUD
FID: 60000796
FType: IBM Cloud user with IAM policies provide administrative privileges for Activity Tracker Service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-user-with-iam-policies-provide-administrative-privileges-for-activity-tracker-service

## Description

Users holding the 'Administrator' role for the Activity Tracker service can read, alter, and delete the audit records that document activity across the account. An access policy that grants a user 'Administrator' on Activity Tracker without narrowing the scope to a region, resource group, or service instance hands that person full control of the audit trail. User accounts are reached through credentials that can be phished, reused across sites, or left active after someone changes role, so the grant is only as strong as the weakest sign-in path protecting it, and it persists until someone reviews it. Compromise of the audit service undermines every other detection that depends on it. Deleted or suppressed events break incident reconstruction, hide lateral movement, and remove the evidence required for forensic and regulatory review, letting an attacker operate with no reliable record of what occurred. Assign users the least privileged role that supports their work, using 'Viewer' or a service-specific role in place of 'Administrator' wherever possible, and scope each policy to a single resource group or instance. Grant elevated access through a group whose membership is reviewed on a fixed cadence, enforce multifactor authentication, and remove policies promptly when a user changes role or leaves.

## Remediation

Manual steps: IBM IAM User, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Users' in the left panel. Select the user which is reported and you want to edit access for. Go to 'Access' tab and under the 'Access policies' section, click on three dots on the right corner of a row for the policy which is having Administrator permission on 'IBM Cloud Activity Tracker ' Service. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
