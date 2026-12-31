# IBM Cloud user with IAM policies provide administrative privileges for Cloud object storage buckets
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_USER
Clouds: IBM_CLOUD
FID: 60000888
FType: IBM Cloud user with IAM policies provide administrative privileges for Cloud object storage buckets
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-user-with-iam-policies-provide-administrative-privileges-for-cloud-object-storage-buckets

## Description

Users holding the 'Administrator' role for Cloud Object Storage can read, overwrite, and delete every object in the buckets the policy covers, along with the bucket configuration itself. An access policy that grants a user 'Administrator' on Cloud Object Storage without narrowing the scope to a resource group, bucket, or service instance gives that person unrestricted reach over stored data. User accounts are reached through credentials that can be phished, reused across sites, or left active after someone changes role, so the exposure of the data follows the weakest sign-in path protecting the account rather than any control on the bucket. Object storage commonly holds backups, exported logs, customer records, and build artefacts. An attacker with administrative rights can exfiltrate that data, encrypt or delete it to force an outage, relax bucket policies until the contents are publicly reachable, or quietly replace artefacts that downstream systems trust. Assign users the least privileged role that supports their work, using a reader or writer role in place of 'Administrator' wherever possible, and scope each policy to a single bucket or resource group. Grant elevated access through a group whose membership is reviewed on a fixed cadence, enforce multifactor authentication, and remove policies promptly when a user changes role or leaves.

## Remediation

Manual steps: IBM IAM User, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', and then click on 'Users' in the left panel. Select the user for whom you want to edit access. Go to the 'Access' tab, and under the 'Access policies' section, click on the three dots on the right corner of a row for the policy that has administrator permission on the 'IBM Cloud Object Storage' service. Click on Remove or Edit to assign limited permission to the policy. Review the policy details that you're about to edit or remove, and confirm by clicking Save or Remove.
