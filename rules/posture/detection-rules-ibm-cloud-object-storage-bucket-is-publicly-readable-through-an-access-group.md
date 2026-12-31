# IBM Cloud Object Storage bucket is publicly readable through an access group
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_CLOUD_OBJECT_STORAGE_BUCKET; IBM_IAM_POLICY
Clouds: IBM_CLOUD
FID: 60000926
FType: IBM Cloud Object Storage bucket is publicly readable through an access group
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-object-storage-bucket-is-publicly-readable-through-an-access-group

## Description

Object Storage buckets granted a reader role through an access policy whose subject is a public access group are readable by principals outside the account, exposing stored objects without any further compromise being required. Access policies bind a role to a subject and a resource. When the subject is a public access group, the grant extends beyond the account's own identities, and a reader role on a bucket resource is sufficient to list and retrieve every object it contains. No credential theft, privilege escalation or network foothold is needed; the exposure follows directly from the policy. Such grants are often introduced to make a single object available and then left in place, with the breadth of the subject misunderstood as narrower than it is. The impact is immediate and complete loss of confidentiality for the bucket's contents, including any data copied there by automated processes after the policy was created. Because retrieval occurs through a legitimate grant, it does not resemble an attack in access logs, and the organisation may remain unaware until the data appears elsewhere. Remove reader roles granted to public access groups and scope access policies to named identities or access groups confined to the account. Where public distribution is genuinely required, serve the specific objects through a controlled mechanism rather than granting bucket-wide read, and alert on new policies naming a public subject.

## Remediation

Manual steps: IBM IAM Policy, IBM Cloud Object Storage Bucket - Manual remediation steps: To remove the public access policy for a bucket, Log in to the IBM Cloud console In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', and click on 'Access groups' in the left panel Click on the 'Public Access' access group Click on the three dots in the right corner of a row for the policy that has the reported resource or bucket name in the Resources section Click on 'Remove' to delete the public access policy in the reported resource Review the policy details that you're about to remove, and confirm by clicking 'Remove'
